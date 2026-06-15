# ConfigPrometheusGafana
Instructions for configuring Prometheus and Grafana on your server cluster

Here’s the full translation of your installation and configuration instructions into English:


## **Prometheus Installation**

### 1. Update system packages  
Open your terminal in Ubuntu Server and make sure everything is up to date before starting the installation:

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Install Prometheus  
Install Prometheus and the basic metrics collector (node-exporter) using apt:

```bash
sudo apt install prometheus prometheus-node-exporter -y
```

### 3. Check service status  
Once installed, the Prometheus service should be active and running. Verify with:

```bash
sudo systemctl status prometheus
```

You should see the status as **active (running)**.

### 4. Access the web interface  
Prometheus includes a handy web interface to check targets and run queries.  

Open a browser and go to your server’s IP with port 9090:  
`http://<YOUR_SERVER_IP>:9090`

From there, you can confirm everything is working and that your machine is monitoring itself.

---

## **Grafana Installation**

### 1. Clean previous configurations  
Remove any old keys or repository lists that may cause conflicts:

```bash
sudo rm -f /etc/apt/keyrings/grafana.gpg
sudo rm -f /etc/apt/sources.list.d/grafana.list
```

### 2. Download the new authorized public key (.asc)  
We’ll use Grafana’s official full-format key to resolve signature issues:

```bash
sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/grafana.asc https://apt.grafana.com/gpg-full.key
sudo chmod 644 /etc/apt/keyrings/grafana.asc
```

### 3. Create the repository pointing to the new key  
Add the repository and tell Ubuntu to verify signatures using the `.asc` file:

```bash
echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
```

### 4. Update the package database  

```bash
sudo apt update
```

### 5. Install Grafana  
Run a clean installation:

```bash
sudo apt install grafana -y
```

Enable and start the service:

```bash
sudo systemctl enable --now grafana-server
```

### 6. Verify service status  

```bash
sudo systemctl status grafana-server
```

---

## **Link Grafana with Prometheus**

### Step 1: Connect Grafana to Prometheus  
If Prometheus is on the same server as Grafana, the connection is direct.  

In Grafana’s UI:

- Click the hamburger menu (three horizontal lines) in the top-left corner.  
- Go to **Connections → Data sources**.  
- Click the blue **Add data source** button.  
- Select **Prometheus** from the list.  
- In **Connection → Prometheus server URL**, enter:  
  `http://localhost:9090`  
- Scroll down and click **Save & test**.  

You should see a green message: *“Data source is working.”*

---

## **Link GitLab CE (GitLab includes Prometheus internally)**

We’ll configure GitLab to expose its metrics.

SSH into your GitLab server and edit the configuration:

```bash
sudo nano /etc/gitlab/gitlab.rb
```

Find or add the following lines (remove `#` if commented):

```ruby
prometheus['enable'] = true
gitlab_exporter['enable'] = true
gitlab_exporter['listen_address'] = '0.0.0.0'
```

Save the file (**Ctrl+O, Enter, Ctrl+X**) and apply changes:

```bash
sudo gitlab-ctl reconfigure
```

---

## **Register Targets in Prometheus**

Now tell your main Prometheus (on Ubuntu) where to scrape metrics from external servers.

Edit the config:

```bash
sudo nano /etc/prometheus/prometheus.yml
```

At the end under `scrape_configs:`, add your new targets (replace example IPs with your real server IPs):

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

alerting:
  alertmanagers:
  - static_configs:
    - targets: ['localhost:9093']

rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"

scrape_configs:
  - job_name: 'prometheus'
    scrape_interval: 15s
    scrape_timeout: 5s
    static_configs:
      - targets: ['localhost:9090']

  - job_name: node
    static_configs:
      - targets: ['localhost:9100']
    relabel_configs:
      - source_labels: [__address__]
        regex: 'localhost:9100'
        target_label: instance
        replacement: 'Prometheus Server'

  - job_name: 'gitlab-server-hardware'
    scrape_interval: 15s
    scrape_timeout: 5s
    static_configs:
      - targets: ['<SERVER_IP>:9100']
    relabel_configs:
      - source_labels: [__address__]
        regex: '<SERVER_IP>:9100'
        target_label: instance
        replacement: 'GitLab Hardware Server'

  - job_name: 'gitlab-app'
    metrics_path: '/metrics'
    scrape_interval: 15s
    scrape_timeout: 5s
    static_configs:
      - targets: ['<SERVER_IP>:9168']
    relabel_configs:
      - source_labels: [__address__]
        regex: '<SERVER_IP>:9168'
        target_label: instance
        replacement: 'GitLab Internal Metrics'

  - job_name: 'gitlab-runner'
    scrape_interval: 15s
    scrape_timeout: 5s
    static_configs:
      - targets: ['<SERVER_IP>:9252']
    relabel_configs:
      - source_labels: [__address__]
        regex: '<SERVER_IP>:9252'
        target_label: instance
        replacement: 'K8s Runner'
```

### Restart Prometheus to apply changes:

```bash
sudo systemctl restart prometheus
```

### Check service status:

```bash
sudo systemctl status prometheus
```

Now you’ve got Prometheus and Grafana installed, linked together, and integrated with GitLab CE for monitoring.  
