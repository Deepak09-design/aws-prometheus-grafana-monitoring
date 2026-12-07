# ☁️ AWS Infrastructure Monitoring & Alerting with Prometheus and Grafana

<p align="center">
  <strong>AWS Cloud • Linux Monitoring • Metrics Visualization • Automated Alerting</strong>
</p>

<p align="center">
  <a href="https://deepak09-design.github.io/aws-prometheus-grafana-monitoring/">
    <img src="https://img.shields.io/badge/🚀_LIVE_PROJECT-View_Animated_Poster-orange?style=for-the-badge" alt="Live Project Poster">
  </a>
  <a href="https://github.com/Deepak09-design/aws-prometheus-grafana-monitoring">
    <img src="https://img.shields.io/badge/GITHUB-View_Repository-181717?style=for-the-badge&logo=github" alt="GitHub Repository">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-EC2-orange?style=flat-square&logo=amazonaws" alt="AWS">
  <img src="https://img.shields.io/badge/Linux-Ubuntu-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Prometheus-Monitoring-E6522C?style=flat-square&logo=prometheus" alt="Prometheus">
  <img src="https://img.shields.io/badge/Grafana-Dashboards-F46800?style=flat-square&logo=grafana" alt="Grafana">
  <img src="https://img.shields.io/badge/Alertmanager-Alert_Routing-red?style=flat-square" alt="Alertmanager">
  <img src="https://img.shields.io/badge/Slack-Notifications-4A154B?style=flat-square&logo=slack" alt="Slack">
</p>

---

## 📌 Project Overview

This project demonstrates a centralized infrastructure monitoring and alerting solution built using **AWS EC2, Prometheus, Grafana, Node Exporter and Alertmanager**.

The environment uses two EC2 instances to separate the application workload from the monitoring stack.

The objective is to collect Linux server metrics, visualize infrastructure performance, evaluate alert conditions and route notifications to Slack.

### ✨ Key Highlights

- Two-instance AWS EC2 monitoring architecture.
- Linux system metrics collection using Node Exporter.
- Prometheus-based metrics scraping and alert evaluation.
- Grafana dashboards for infrastructure visibility.
- Alertmanager for alert routing.
- Slack notification workflow for monitoring alerts.
- PromQL-based CPU utilization alert example.

## 🌐 Live Project Presentation

<p align="center">
  <a href="https://deepak09-design.github.io/aws-prometheus-grafana-monitoring/">
    <img src="https://img.shields.io/badge/OPEN-Live_Animated_Monitoring_Poster-orange?style=for-the-badge" alt="Open Live Poster">
  </a>
</p>

The animated HTML poster presents the project architecture, monitoring pipeline, illustrative infrastructure metrics and an example alert notification.

> **Note:** Animated metric values and the Slack notification shown in the poster are illustrative demonstrations. They are not a live feed from AWS or proof of a real notification delivery.

---

## 🏗️ System Architecture

The infrastructure is divided into two EC2 instances.

| Instance | Components | Responsibility |
|---|---|---|
| Application Server | Linux, Node Exporter | Exposes server performance metrics |
| Monitoring Server | Prometheus, Grafana, Alertmanager | Collects, visualizes and routes monitoring alerts |

### Architecture Diagram

```mermaid
flowchart TB
    subgraph AWS["AWS Cloud Infrastructure"]
        APP["Application EC2 Instance<br/>Linux / Ubuntu"]
        NE["Node Exporter<br/>Port 9100"]

        subgraph MON["Monitoring EC2 Instance"]
            PROM["Prometheus<br/>Port 9090"]
            GRAF["Grafana<br/>Port 3000"]
            AM["Alertmanager<br/>Port 9093"]
        end

        APP --> NE
        NE -->|"Metrics Scraping"| PROM
        PROM -->|"Prometheus Data Source"| GRAF
        PROM -->|"Alert Rules"| AM
    end

    AM -->|"Alert Notifications"| SLACK["Slack Channel"]
```

## ⚙️ How the Monitoring Pipeline Works

1. **Node Exporter** collects Linux system metrics from the application server.
2. **Prometheus** periodically scrapes metrics from the configured Node Exporter target.
3. **Prometheus TSDB** stores collected metrics as time-series data.
4. **Grafana** queries Prometheus and displays infrastructure metrics in dashboards.
5. **Prometheus Alert Rules** evaluate configured monitoring conditions.
6. **Alertmanager** receives firing alerts and handles alert routing.
7. **Slack** receives notifications through the configured integration.

---

## 📸 Project Implementation Screenshots

The following screenshots document the monitoring environment and its key components.

### 01 — AWS EC2 Infrastructure

![AWS EC2 Instances](screenshots/05-aws-ec2-instances.png)

*Two EC2 instances supporting the application and monitoring architecture.*

### 02 — Prometheus Alert Rules

![Prometheus Alert Rules](screenshots/01-prometheus-alert-rules.png)

*Configured alert rules for infrastructure monitoring.*

### 03 — Prometheus CPU Alert

![Prometheus CPU Alert](screenshots/02-prometheus-high-cpu-pending.png)

*Prometheus alert evaluation and high CPU alert state.*

### 04 — Grafana Monitoring Dashboard

![Grafana Node Exporter Dashboard](screenshots/03-grafana-node-exporter-dashboard.png)

*Infrastructure metrics visualized through Grafana.*

### 05 — Slack Alert Notifications

![Slack Alert Notifications](screenshots/04-slack-alert-notifications.png)

*Slack notification view for monitoring alerts.*

---

## 🚨 Alerting and PromQL

The project covers the following alert categories:

| Alert Name | Monitoring Purpose |
|---|---|
| `HighCPUUsage` | Identifies high CPU utilization |
| `HighMemoryUsage` | Identifies high memory utilization |
| `HighDiskUsage` | Identifies high disk utilization |
| `EC2ServerDown` | Detects an unavailable monitoring target |

### Example: High CPU Usage Alert

The following PromQL expression calculates CPU utilization using idle CPU time and checks whether it exceeds 85%.

```promql
100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100 > 85
```

Example alert duration:

```yaml
for: 2m
```

This means the condition must remain true for two minutes before the alert becomes firing, subject to the complete rule configuration.

---

## 🔌 Important Network Ports

| Port | Service | Purpose |
|---:|---|---|
| 22 | SSH | Linux server administration |
| 9100 | Node Exporter | Exposes system metrics |
| 9090 | Prometheus | Metrics collection and query interface |
| 3000 | Grafana | Monitoring dashboards |
| 9093 | Alertmanager | Alert management interface |

**Security:** Monitoring ports should only be accessible from required trusted sources. Avoid exposing monitoring interfaces publicly without appropriate access controls.

---

## 🧰 Technology Stack

| Technology | Role in the Project |
|---|---|
| AWS EC2 | Cloud-based virtual servers |
| Linux / Ubuntu | Server operating system |
| Node Exporter | System metrics exporter |
| Prometheus | Metrics collection and alert evaluation |
| PromQL | Metrics query and alert expressions |
| Grafana | Metrics visualization and dashboards |
| Alertmanager | Alert grouping and routing |
| Slack | Alert notification destination |
| Git & GitHub | Source control and project hosting |
| HTML, CSS & JavaScript | Animated project presentation |

---

## 🔐 Security and Monitoring Considerations

- Restrict SSH access to trusted IP addresses.
- Apply least-privilege access wherever possible.
- Limit monitoring ports to required sources.
- Protect Grafana and Prometheus interfaces with appropriate access controls.
- Do not commit AWS credentials, private keys, webhook URLs or other secrets.
- Prefer private networking for communication between monitoring components.

---

## 📁 Repository Structure

```text
aws-prometheus-grafana-monitoring/
│
├── README.md
│
├── docs/
│   └── index.html
│
├── documentation/
│   └── architecture.md
│
├── prometheus/
│
├── grafana/
│
├── alertmanager/
│
└── screenshots/
    ├── 01-prometheus-alert-rules.png
    ├── 02-prometheus-high-cpu-pending.png
    ├── 03-grafana-node-exporter-dashboard.png
    ├── 04-slack-alert-notifications.png
    └── 05-aws-ec2-instances.png
```

---

## 🎯 Skills Demonstrated

- AWS EC2 infrastructure setup and administration
- Linux server monitoring and troubleshooting
- Node Exporter installation and metrics collection
- Prometheus configuration and target monitoring
- PromQL queries and alert rule configuration
- Grafana data source integration and dashboards
- Alertmanager configuration and notification routing
- Slack alert integration
- Monitoring architecture and infrastructure visibility
- Git, GitHub and technical documentation

---

## 👨‍💻 Author

**Deepak Gouda**

Cloud & DevOps Projects | AWS | Linux | Terraform | Monitoring

📍 Hyderabad, India

- **GitHub:** [Deepak09-design](https://github.com/Deepak09-design)
- **LinkedIn:** [Connect on LinkedIn](https://www.linkedin.com/in/deepak-gouda-38805731a/)
- **Project Repository:** [AWS Prometheus Grafana Monitoring](https://github.com/Deepak09-design/aws-prometheus-grafana-monitoring)
- **Live Project Poster:** [View Project](https://deepak09-design.github.io/aws-prometheus-grafana-monitoring/)

---

<p align="center">
  <strong>Built with AWS, Prometheus, Grafana and open-source monitoring tools.</strong>
  <br>
  <sub>Learning by building. Monitoring with visibility. Improving through automation.</sub>
</p>