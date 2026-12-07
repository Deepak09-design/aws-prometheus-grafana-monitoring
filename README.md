# AWS Infrastructure Monitoring & Alerting

<p align="center">

**Monitor Infrastructure · Visualize Performance · Detect Issues · Automate Alerts**

![AWS](https://img.shields.io/badge/AWS-EC2-orange?logo=amazonaws&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?logo=grafana&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420?logo=ubuntu&logoColor=white)
![Alertmanager](https://img.shields.io/badge/Alertmanager-Alert_Routing-red)
![Slack](https://img.shields.io/badge/Slack-Notifications-4A154B?logo=slack&logoColor=white)

</p>

---

## 🚀 Project Overview

A hands-on AWS infrastructure monitoring project built to monitor Linux servers, visualize system performance, and deliver alert notifications.

The architecture uses **two Amazon EC2 instances**:

- **Application Server:** Runs the monitored application environment and Node Exporter.
- **Monitoring Server:** Hosts Prometheus, Grafana, and Alertmanager.

Prometheus collects system metrics, Grafana visualizes the data, and Alertmanager routes configured alerts to Slack.

## 🏗️ Architecture

```mermaid
flowchart TB
    subgraph AWS["AWS CLOUD"]
        subgraph APP["APPLICATION EC2"]
            LINUX["Ubuntu Linux Server"]
            NODE["Node Exporter :9100"]
            LINUX --> NODE
        end

        subgraph MON["MONITORING EC2"]
            PROM["Prometheus :9090"]
            GRAF["Grafana :3000"]
            AM["Alertmanager :9093"]
            PROM --> GRAF
            PROM --> AM
        end

        NODE -->|"System Metrics"| PROM
    end

    AM -->|"Alert Notifications"| SLACK["Slack"]
```

## ⚙️ Monitoring Workflow

| Component | Responsibility |
|---|---|
| AWS EC2 | Provides cloud server infrastructure |
| Node Exporter | Exposes Linux system metrics |
| Prometheus | Scrapes and stores time-series metrics |
| PromQL | Queries and evaluates monitoring data |
| Grafana | Visualizes metrics through dashboards |
| Alertmanager | Routes and manages firing alerts |
| Slack | Receives alert notifications |

## 📸 Project Screenshots

### 1. AWS EC2 Infrastructure

![AWS EC2 Instances](screenshots/05-aws-ec2-instances.png)

### 2. Prometheus Alert Rules

![Prometheus Alert Rules](screenshots/01-prometheus-alert-rules.png)

### 3. Prometheus CPU Alert

![Prometheus High CPU Alert](screenshots/02-prometheus-high-cpu-pending.png)

### 4. Grafana Monitoring Dashboard

![Grafana Node Exporter Dashboard](screenshots/03-grafana-node-exporter-dashboard.png)

### 5. Slack Alert Notifications

![Slack Alert Notifications](screenshots/04-slack-alert-notifications.png)

## 🚨 Alerting and Monitoring

The project includes monitoring for infrastructure conditions such as:

| Alert | Purpose |
|---|---|
| HighCPUUsage | Detects high CPU utilization |
| HighMemoryUsage | Detects high memory utilization |
| HighDiskUsage | Detects high disk utilization |
| EC2ServerDown | Detects unavailable monitoring targets |

### Example Prometheus CPU Query

```promql
100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100
```

Example condition to detect CPU utilization above 85%:

```promql
100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100 > 85
```

### Alert Flow

1. Node Exporter exposes server metrics.
2. Prometheus scrapes the metrics.
3. Prometheus evaluates configured alert rules.
4. Alertmanager receives and routes firing alerts.
5. Slack receives the configured notification.

## 🧰 Technology Stack

| Category | Technology |
|---|---|
| Cloud Platform | AWS |
| Compute | Amazon EC2 |
| Operating System | Ubuntu Linux |
| Metrics Exporter | Node Exporter |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Alert Routing | Alertmanager |
| Notifications | Slack |
| Query Language | PromQL |

## 🔐 Security Considerations

- Restrict SSH access to trusted IP addresses.
- Allow monitoring traffic only from authorized sources.
- Avoid exposing Prometheus, Grafana, and Alertmanager publicly.
- Use secure credentials for Grafana and Slack integrations.
- Never commit AWS credentials or Slack webhook URLs to GitHub.

## 📂 Repository Structure

```text
aws-prometheus-grafana-monitoring/
│
├── alertmanager/
├── docs/
│   ├── index.html
│   └── AWS Monitoring & Alerting Poster.html
│
├── documentation/
│   └── architecture.md
│
├── grafana/
├── prometheus/
│
├── screenshots/
│   ├── 01-prometheus-alert-rules.png
│   ├── 02-prometheus-high-cpu-pending.png
│   ├── 03-grafana-node-exporter-dashboard.png
│   ├── 04-slack-alert-notifications.png
│   └── 05-aws-ec2-instances.png
│
└── README.md
```

## 🌐 Interactive HTML Project Presentation

Explore the animated project poster showing the AWS monitoring architecture, metrics, dashboards, and alert notification workflow.

<p align="center">

[![OPEN INTERACTIVE PROJECT POSTER](https://img.shields.io/badge/OPEN-INTERACTIVE%20PROJECT%20POSTER-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://deepak09-design.github.io/aws-prometheus-grafana-monitoring/)

</p>

[View HTML source file](docs/AWS%20Monitoring%20%26%20Alerting%20Poster.html)

## 🎯 Key Skills Demonstrated

- AWS EC2 infrastructure management
- Linux server administration
- Prometheus metrics collection
- Node Exporter configuration
- PromQL queries and alert rules
- Grafana dashboard monitoring
- Alertmanager configuration
- Slack alert integration
- Infrastructure monitoring and troubleshooting

## 👨‍💻 Author

**Deepak Gouda**

Aspiring AWS Cloud & DevOps Engineer

- GitHub: [Deepak09-design](https://github.com/Deepak09-design)
- Project Repository: [AWS Prometheus Grafana Monitoring](https://github.com/Deepak09-design/aws-prometheus-grafana-monitoring)

---

<p align="center">

**MONITORING · VISIBILITY · RELIABILITY · AUTOMATION**

*Built with AWS and open-source monitoring technologies.*

</p>