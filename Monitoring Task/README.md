# Monitoring Task using AWS EC2, Prometheus, Grafana and Node Exporter

## Objective

Install Prometheus, Grafana, and Node Exporter on an AWS EC2 Linux instance, connect Prometheus with Grafana, and create a monitoring dashboard to visualize CPU, Memory, Disk, and Network metrics.

---

## Technologies Used

* AWS EC2 (Amazon Linux 2023)
* Prometheus
* Grafana
* Node Exporter

---

## Architecture

Node Exporter → Prometheus → Grafana Dashboard

Node Exporter collects system metrics from the EC2 instance. Prometheus scrapes and stores these metrics. Grafana connects to Prometheus and visualizes the collected metrics through dashboards.

---

## EC2 Instance Configuration

### Instance Details

* Instance Name: Monitoring-Server
* Operating System: Amazon Linux 2023
* Instance Type: t2.micro

### Security Group Inbound Rules

| Type       | Port |
| ---------- | ---- |
| SSH        | 22   |
| HTTP       | 80   |
| Custom TCP | 3000 |
| Custom TCP | 9090 |
| Custom TCP | 9100 |

---

## System Update

```bash
sudo dnf update -y
```

---

## Prometheus Installation

### Download Prometheus

```bash
wget https://github.com/prometheus/prometheus/releases/download/v3.5.0/prometheus-3.5.0.linux-amd64.tar.gz
```

### Extract Prometheus

```bash
tar -xvf prometheus-3.5.0.linux-amd64.tar.gz
```

### Navigate to Prometheus Directory

```bash
cd prometheus-3.5.0.linux-amd64
```

### Start Prometheus

```bash
./prometheus --config.file=prometheus.yml
```

### Access Prometheus

```text
http://<PUBLIC-IP>:9090
```

---

## Node Exporter Installation

### Download Node Exporter

```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.9.1/node_exporter-1.9.1.linux-amd64.tar.gz
```

### Extract Node Exporter

```bash
tar -xvf node_exporter-1.9.1.linux-amd64.tar.gz
```

### Navigate to Node Exporter Directory

```bash
cd node_exporter-1.9.1.linux-amd64
```

### Start Node Exporter

```bash
./node_exporter
```

### Access Node Exporter Metrics

```text
http://<PUBLIC-IP>:9100/metrics
```

---

## Configure Prometheus to Monitor Node Exporter

### Edit Prometheus Configuration File

```bash
nano prometheus.yml
```

### Add Node Exporter Configuration

```yaml
scrape_configs:
  - job_name: "prometheus"

    static_configs:
      - targets: ["localhost:9090"]
        labels:
          app: "prometheus"

  - job_name: "node_exporter"

    static_configs:
      - targets: ["localhost:9100"]
```

### Restart Prometheus

```bash
kill <PROMETHEUS_PID>
```

```bash
./prometheus --config.file=prometheus.yml
```

### Verify Targets

```text
http://<PUBLIC-IP>:9090/targets
```

Expected Result:

```text
localhost:9090  UP
localhost:9100  UP
```

---

## Grafana Installation

### Create Grafana Repository

```bash
sudo tee /etc/yum.repos.d/grafana.repo <<EOF
[grafana]
name=Grafana
baseurl=https://rpm.grafana.com
repo_gpgcheck=1
enabled=1
gpgcheck=1
gpgkey=https://rpm.grafana.com/gpg.key
sslverify=1
EOF
```

### Install Grafana

```bash
sudo dnf install grafana -y
```

### Enable Grafana Service

```bash
sudo systemctl enable grafana-server
```

### Start Grafana Service

```bash
sudo systemctl start grafana-server
```

### Check Grafana Status

```bash
sudo systemctl status grafana-server
```

### Reset Admin Password

```bash
sudo grafana cli admin reset-admin-password Admin@123
```

### Access Grafana

```text
http://<PUBLIC-IP>:3000
```

Login Credentials:

```text
Username : admin
Password : Admin@123
```

---

## Connect Prometheus to Grafana

1. Open Grafana.
2. Navigate to Connections → Data Sources.
3. Click Add Data Source.
4. Select Prometheus.
5. Enter URL:

```text
http://localhost:9090
```

6. Click Save & Test.

Expected Message:

```text
Successfully queried the Prometheus API
```

---

## Dashboard Configuration

### Import Dashboard

Dashboard ID:

```text
1860
```

### Dashboard Name

Node Exporter Full Dashboard

### Select Data Source

```text
Prometheus
```

### Click Import

---

## Monitoring Metrics

The Grafana dashboard displays:

* CPU Usage
* Memory Usage
* Disk Usage
* Network Traffic
* System Load
* File System Statistics

---

## Result

Successfully deployed a complete monitoring solution using AWS EC2, Prometheus, Node Exporter, and Grafana. Real-time system monitoring dashboards were created to visualize server health and performance metrics.
