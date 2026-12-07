# ☁️ AWS Infrastructure Monitoring & Alerting

### Centralized Linux Server Monitoring with Prometheus, Grafana & Alertmanager

\<p align="center">   \<strong>MONITOR • VISUALIZE • DETECT • NOTIFY\</strong> \</p>

\<p align="center">   \<a href="[https://deepak09-design.github.io/aws-prometheus-grafana-monitoring/](https://deepak09-design.github.io/aws-prometheus-grafana-monitoring/)">     \<img src="[https://img.shields.io/badge/🚀\_LIVE_PROJECT-View_Animated_Poster-orange?style=for-the-badge](https://img.shields.io/badge/🚀_LIVE_PROJECT-View_Animated_Poster-orange?style=for-the-badge)" alt="Live Project">   \</a>   \<a href="[https://github.com/Deepak09-design/aws-prometheus-grafana-monitoring](https://github.com/Deepak09-design/aws-prometheus-grafana-monitoring)">     \<img src="[https://img.shields.io/badge/GITHUB-Source_Code-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GITHUB-Source_Code-181717?style=for-the-badge\&logo=github)" alt="GitHub">   \</a> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/AWS-EC2-orange?style=flat-square&logo=amazonaws](https://img.shields.io/badge/AWS-EC2-orange?style=flat-square\&logo=amazonaws)" alt="AWS">   \<img src="[https://img.shields.io/badge/Linux-Ubuntu-FCC624?style=flat-square&logo=linux&logoColor=black](https://img.shields.io/badge/Linux-Ubuntu-FCC624?style=flat-square\&logo=linux\&logoColor=black)" alt="Linux">   \<img src="[https://img.shields.io/badge/Prometheus-Monitoring-E6522C?style=flat-square&logo=prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?style=flat-square\&logo=prometheus)" alt="Prometheus">   \<img src="[https://img.shields.io/badge/Grafana-Dashboards-F46800?style=flat-square&logo=grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?style=flat-square\&logo=grafana)" alt="Grafana">   \<img src="[https://img.shields.io/badge/Alertmanager-Alert_Routing-red?style=flat-square](https://img.shields.io/badge/Alertmanager-Alert_Routing-red?style=flat-square)" alt="Alertmanager">   \<img src="[https://img.shields.io/badge/Slack-Notifications-4A154B?style=flat-square&logo=slack](https://img.shields.io/badge/Slack-Notifications-4A154B?style=flat-square\&logo=slack)" alt="Slack"> \</p>

---

## 🚀 Project Overview

A hands-on **AWS infrastructure monitoring and alerting project** designed to monitor Linux server performance using open-source observability tools.

The solution uses two Amazon EC2 instances to separate the application workload from the monitoring environment.

**Prometheus** collects and evaluates metrics, **Grafana** visualizes infrastructure performance, and **Alertmanager** handles alert routing to Slack.

The project demonstrates how cloud infrastructure can be monitored through centralized metrics collection, dashboards and alert notifications.

## 🌐 Live Project Presentation

\<p align="center">
&#x20; \<a href="[https://deepak09-design.github.io/aws-prometheus-grafana-monitoring/](https://deepak09-design.github.io/aws-prometheus-grafana-monitoring/)">
&#x20;   \<img src="[https://img.shields.io/badge/OPEN_LIVE_ANIMATED_POSTER-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white](https://img.shields.io/badge/OPEN_LIVE_ANIMATED_POSTER-FF9900?style=for-the-badge\&logo=amazonaws\&logoColor=white)" alt="Open Live Poster">
&#x20; \</a>
\</p>

Explore the animated HTML presentation for an overview of the architecture, monitoring pipeline and alerting concept.

> **Note:** The animated metrics and notification shown in the poster are illustrative visual examples, not a live telemetry feed or proof of real-time alert delivery.

---

## 🏗️ Infrastructure Architecture

The monitoring environment is organized across two EC2 instances.

| Infrastructure     | Components                        | Responsibility                                    |
| ------------------ | --------------------------------- | ------------------------------------------------- |
| Application Server | Linux, Node Exporter              | Exposes system performance metrics                |
| Monitoring Server  | Prometheus, Grafana, Alertmanager | Collects, visualizes and routes monitoring alerts |

### Architecture Diagram

```mermaid
flowchart TB
    subgraph AWS["☁️ AWS CLOUD"]
        subgraph APP["APPLICATION EC2"]
            LINUX["Linux / Ubuntu"]
            NODE["Node Exporter<br/>:9100"]
            LINUX --> NODE
        end

        subgraph MON["MONITORING EC2"]
            PROM["Prometheus<br/>:9090"]
            GRAF["Grafana<br/>:3000"]
            ALERT["Alertmanager<br/>:9093"]

            PROM --> GRAF
            PROM --> ALERT
        end

        NODE -->|"Metrics Scraping"| PROM
    end

    ALERT -->|"Alert Notifications"| SLACK["Slack Channel"]
```

## ⚙️ Monitoring Workflow

| Step | Component       | Operation                                                 |
| ---: | --------------- | --------------------------------------------------------- |
|   01 | Node Exporter   | Exposes Linux system metrics                              |
|   02 | Prometheus      | Scrapes configured monitoring targets                     |
|   03 | Prometheus TSDB | Stores time-series metrics                                |
|   04 | Grafana         | Queries Prometheus and displays dashboards                |
|   05 | Alert Rules     | Evaluates configured monitoring conditions                |
|   06 | Alertmanager    | Receives and routes firing alerts                         |
|   07 | Slack           | Receives notifications through the configured integration |

---

## 📸 Project Screenshots

Screenshots documenting the infrastructure and monitoring implementation.

### 01 — AWS EC2 Infrastructure



*Two EC2 instances for application and monitoring workloads.*

### 02 — Prometheus Alert Rules



*Prometheus alert rule configuration.*

### 03 — Prometheus CPU Alert



*Prometheus alert evaluation and CPU alert state.*

### 04 — Grafana Monitoring Dashboard



*Infrastructure metrics visualized using Grafana.*

### 05 — Slack Alert Notifications



*Slack notification view for monitoring alerts.*

---

## 🚨 Alerting & PromQL

The monitoring solution covers these alert categories:

| Alert Name        | Monitoring Objective                  |
| ----------------- | ------------------------------------- |
| `HighCPUUsage`    | Detect high CPU utilization           |
| `HighMemoryUsage` | Monitor memory utilization            |
| `HighDiskUsage`   | Monitor disk utilization              |
| `EC2ServerDown`   | Detect unavailable monitoring targets |

### Example: High CPU Utilization

The following PromQL expression calculates CPU utilization based on idle CPU time and checks whether it exceeds 85%.

```promql
100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100 > 85
```

Example alert duration:

```yaml
for: 2m
```

The condition must remain true for the configured duration before the alert transitions to firing.

---

## 🔌 Network Ports

| Port | Service       | Purpose                         |
| ---: | ------------- | ------------------------------- |
|   22 | SSH           | Remote server administration    |
| 9100 | Node Exporter | Linux metrics endpoint          |
| 9090 | Prometheus    | Metrics collection and querying |
| 3000 | Grafana       | Monitoring dashboards           |
| 9093 | Alertmanager  | Alert management                |

**Security best practice:** Restrict access to monitoring ports using AWS Security Groups. Expose only the services and sources that are required.

---

## 🧰 Technology Stack

| Technology             | Usage                                  |
| ---------------------- | -------------------------------------- |
| Amazon EC2             | Cloud infrastructure                   |
| Linux / Ubuntu         | Server administration                  |
| Node Exporter          | System metrics collection              |
| Prometheus             | Metrics scraping and alert evaluation  |
| PromQL                 | Metrics queries and alert expressions  |
| Grafana                | Dashboards and visualization           |
| Alertmanager           | Alert routing and management           |
| Slack                  | Notification destination               |
| Git & GitHub           | Version control and repository hosting |
| HTML, CSS & JavaScript | Animated project presentation          |

---

## 🔐 Security Considerations

- Restrict SSH access to trusted IP addresses.
- Use least-privilege access wherever possible.
- Limit monitoring ports to authorized sources.
- Protect Grafana, Prometheus and Alertmanager interfaces.
- Never commit AWS credentials, private keys or Slack webhook URLs.
- Prefer private networking for communication between infrastructure components.

---

## 📁 Repository Structure

```text
aws-prometheus-grafana-monitoring/
│
├── README.md
├── .gitignore
│
├── docs/
│   └── index.html
│
├── documentation/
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

- AWS EC2 infrastructure management
- Linux administration and monitoring
- Node Exporter metrics collection
- Prometheus configuration and target monitoring
- PromQL queries and alert rule concepts
- Grafana dashboards and visualization
- Alertmanager alert routing
- Slack notification integration
- Cloud monitoring architecture
- Infrastructure troubleshooting
- Git and GitHub documentation

---

## 👨‍💻 About the Author

\<p align="center">   \<strong>DEEPAK GOUDA\</strong>   \<br>   AWS Cloud | Linux | DevOps | Infrastructure Monitoring   \<br>   Hyderabad, India \</p>

\<p align="center">   \<a href="[https://github.com/Deepak09-design](https://github.com/Deepak09-design)">     \<img src="[https://img.shields.io/badge/GitHub-Deepak09--design-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-Deepak09--design-181717?style=for-the-badge\&logo=github)" alt="GitHub Profile">   \</a>   \<a href="[https://www.linkedin.com/in/deepak-gouda-38805731a/](https://www.linkedin.com/in/deepak-gouda-38805731a/)">     \<img src="[https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge\&logo=linkedin)" alt="LinkedIn Profile">   \</a> \</p>

\<p align="center">   \<strong>Building practical cloud projects. Learning through implementation. Growing with DevOps.\</strong> \</p>

\<p align="center">   ⭐ If you find this project useful, consider giving the repository a star! \</p>
