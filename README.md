### Prometheus + Node Exporter Installation Guide

### This guide explains how to install and configure Prometheus and Node Exporter from tarballs on Linux using systemd services.

# 1. Node Exporter Installation
Step 1: Download Node Exporter
```
cd /tmp
wget https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-amd64.tar.gz
tar -xzf node_exporter-1.7.0.linux-amd64.tar.gz
cd node_exporter-1.7.0.linux-amd64
```
# Step 2: Create system user
```
sudo useradd --system --no-create-home --shell /usr/sbin/nologin node_exporter
```

# Step 3: Move binary and set permissions
```
sudo cp node_exporter /usr/local/bin/
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter
```

# Step 4: Create systemd service
```
sudo nano /etc/systemd/system/node_exporter.service
```

Paste the following into the file:
```
[Unit]
Description=Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```
# Step 5: Enable and start Node Exporter
```
sudo systemctl daemon-reexec
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
sudo systemctl status node_exporter
```

Verify Node Exporter metrics:
```
curl localhost:9100/metrics
```
## 2. Prometheus Installation
# Step 1: Download Prometheus
```
cd /tmp
wget https://github.com/prometheus/prometheus/releases/download/v2.46.0/prometheus-2.46.0.linux-amd64.tar.gz
tar -xzf prometheus-2.46.0.linux-amd64.tar.gz
cd prometheus-2.46.0.linux-amd64
```

# Step 2: Create user and directories
```
sudo useradd --system --no-create-home --shell /usr/sbin/nologin prometheus
sudo mkdir -p /etc/prometheus
sudo mkdir -p /var/lib/prometheus
```
# Step 3: Move binaries and set permissions
```
sudo cp prometheus promtool /usr/local/bin/
sudo chown prometheus:prometheus /usr/local/bin/prometheus /usr/local/bin/promtool
```
# Step 4: Move configuration
```
sudo cp prometheus.yml /etc/prometheus/
```
# Optional: copy consoles if available
```
# sudo cp -r consoles console_libraries /etc/prometheus/
sudo chown -R prometheus:prometheus /etc/prometheus
sudo chown -R prometheus:prometheus /var/lib/prometheus
```

# Step 5: Create systemd service
```
sudo nano /etc/systemd/system/prometheus.service
```

Paste the following:
```
[Unit]
Description=Prometheus
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

# Step 6: Enable and start Prometheus
```
sudo systemctl daemon-reexec
sudo systemctl daemon-reload
sudo systemctl enable --now prometheus
sudo systemctl status prometheus
```

Prometheus UI is available at http://localhost:9090

## 3. Configure Prometheus to Scrape Node Exporter

Edit Prometheus configuration:
```
sudo nano /etc/prometheus/prometheus.yml
```

Add the following scrape job under scrape_configs:
```
scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']
```

Reload Prometheus:
```
sudo systemctl restart prometheus
```

Verify targets in Prometheus UI: http://localhost:9090/targets

## 4. Optional: Firewall Rules
```
sudo ufw allow 9090/tcp
sudo ufw allow 9100/tcp
```

## 5. Notes / Best Practices

Use dedicated non-root users for services.

Separate binaries, configs, and data (/usr/local/bin, /etc/prometheus, /var/lib/prometheus).

Restart=on-failure ensures automatic recovery.

Node Exporter runs on port 9100; Prometheus on 9090.

For production, consider Alertmanager, TLS, authentication, and redundant Prometheus servers.

Tarball installs require manual updates; keep track of releases.
