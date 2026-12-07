# AWS Infrastructure Monitoring & Alerting

### Centralized Linux Server Monitoring with Prometheus, Grafana and Alertmanager

<p align="center">
  <strong>MONITOR · VISUALIZE · DETECT · NOTIFY</strong>
</p>

<p align="center">
  <a href="https://deepak09-design.github.io/aws-prometheus-grafana-monitoring/">🌐 VIEW LIVE PROJECT POSTER</a>
  &nbsp; | &nbsp;
  <a href="https://github.com/Deepak09-design/aws-prometheus-grafana-monitoring">💻 VIEW GITHUB REPOSITORY</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-EC2-orange?logo=amazonaws" alt="AWS EC2">
  <img src="https://img.shields.io/badge/Linux-Ubuntu-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Prometheus-Monitoring-E6522C?logo=prometheus" alt="Prometheus">
  <img src="https://img.shields.io/badge/Grafana-Dashboards-F46800?logo=grafana" alt="Grafana">
  <img src="https://img.shields.io/badge/Alertmanager-Alert_Routing-red" alt="Alertmanager">
  <img src="https://img.shields.io/badge/Slack-Notifications-4A154B?logo=slack" alt="Slack">
</p>

---

## 1. Project Overview

This project demonstrates an AWS-based infrastructure monitoring and alerting environment using two Amazon EC2 instances and open-source monitoring tools.

The monitoring solution is designed to collect Linux server metrics, visualize infrastructure performance, evaluate alert conditions and route notifications to Slack.

**Main objectives:**

- Monitor Linux server performance.
- Collect metrics using Node Exporter.
- Scrape and store metrics with Prometheus.
- Visualize performance through Grafana dashboards.
- Configure alert rules for infrastructure monitoring.
- Route alerts through Alertmanager to Slack.

## 2. Live Project Poster

**[Open the AWS Monitoring Animated HTML Poster](https://deepak09-design.github.io/aws-prometheus-grafana-monitoring/)**

The poster presents the monitoring architecture, metrics pipeline and alerting concept.

> Note: Animated metric values and the Slack notification shown in the poster are illustrative examples. They are not a live feed from AWS infrastructure.

## 3. Infrastructure Architecture

The project uses two EC2 instances with separate responsibilities.

| EC2 Instance | Components | Responsibility |
|---|---|---|
| Application Server | Linux, Node Exporter | Exposes server performance metrics |
| Monitoring Server | Prometheus, Grafana, Alertmanager | Collects, visualizes and routes monitoring alerts |

### Architecture Diagram

```mermaid
flowchart TB
    subgraph AWS["AWS CLOUD"]
        subgraph APP["APPLICATION EC2"]
            LINUX["Linux / Ubuntu"]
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

        NODE -->|"Metrics scraping"| PROM
    end

    AM -->|"Alert notifications"| SLACK["Slack"]
```

## 4. Monitoring Workflow

1. Node Exporter exposes Linux system metrics.
2. Prometheus scrapes the configured Node Exporter target.
3. Prometheus stores collected metrics as time-series data.
4. Grafana queries Prometheus for dashboard visualization.
5. Prometheus evaluates configured alert rules.
6. Alertmanager receives and routes firing alerts.
7. Slack receives notifications through the configured integration.

## 5. Project Screenshots

### AWS EC2 Infrastructure

![AWS EC2 Instances](screenshots/05-aws-ec2-instances.png)

*Application and monitoring EC2 instances.*

### Prometheus Alert Rules

![Prometheus Alert Rules](screenshots/01-prometheus-alert-rules.png)

*Prometheus alert rule configuration.*

### Prometheus CPU Alert

![Prometheus CPU Alert](screenshots/02-prometheus-high-cpu-pending.png)

*Prometheus CPU alert evaluation.*

### Grafana Monitoring Dashboard

![Grafana Dashboard](screenshots/03-grafana-node-exporter-dashboard.png)

*Linux infrastructure metrics visualized through Grafana.*

### Slack Alert Notifications

![Slack Notifications](screenshots/04-slack-alert-notifications.png)

*Slack notification screenshot.*

## 6. Alerting and PromQL

The project covers the following monitoring alert categories:

| Alert | Purpose |
|---|---|
| `HighCPUUsage` | Detects high CPU utilization |
| `HighMemoryUsage` | Monitors memory utilization |
| `HighDiskUsage` | Monitors disk utilization |
| `EC2ServerDown` | Detects unavailable monitoring targets |

### Example: High CPU Utilization

The following PromQL expression calculates CPU utilization from idle CPU time and checks whether it exceeds 85%.

```promql
100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100 > 85
```

Example alert duration:

```yaml
for: 2m
```

The alert becomes firing only after the configured condition remains true for the specified duration.

## 7. Network Ports

| Port | Service | Purpose |
|---:|---|---|
| 22 | SSH | Remote server administration |
| 9100 | Node Exporter | System metrics endpoint |
| 9090 | Prometheus | Metrics collection and queries |
| 3000 | Grafana | Monitoring dashboards |
| 9093 | Alertmanager | Alert management |

**Security:** Restrict access to monitoring ports through AWS Security Groups. Allow only the required trusted sources.

## 8. Technology Stack

| Technology | Purpose |
|---|---|
| Amazon EC2 | Cloud infrastructure |
| Linux / Ubuntu | Server operating system |
| Node Exporter | System metrics collection |
| Prometheus | Metrics scraping and alert evaluation |
| PromQL | Metrics queries and alert expressions |
| Grafana | Dashboards and visualization |
| Alertmanager | Alert routing |
| Slack | Notification destination |
| Git and GitHub | Version control and project hosting |
| HTML, CSS and JavaScript | Project presentation |

## 9. Security Considerations

- Restrict SSH access to trusted IP addresses.
- Apply least-privilege access.
- Limit monitoring ports to authorized sources.
- Protect Prometheus, Grafana and Alertmanager interfaces.
- Never commit AWS credentials, private keys or Slack webhook URLs.
- Prefer private networking for communication between monitoring components.

## 10. Repository Structure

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

## 11. Skills Demonstrated

- AWS EC2 infrastructure management
- Linux administration and monitoring
- Node Exporter metrics collection
- Prometheus configuration and monitoring
- PromQL queries and alert rules
- Grafana dashboards and visualization
- Alertmanager configuration and alert routing
- Slack notification integration
- Cloud infrastructure monitoring
- Git and GitHub project management

## 12. Author

**Deepak Gouda**

AWS Cloud | Linux | DevOps | Infrastructure Monitoring

Hyderabad, India

- **GitHub:** [Deepak09-design](https://github.com/Deepak09-design)
- **LinkedIn:** [Connect on LinkedIn](https://www.linkedin.com/in/deepak-gouda-38805731a/)
- **Project Repository:** [AWS Prometheus Grafana Monitoring](https://github.com/Deepak09-design/aws-prometheus-grafana-monitoring)
- **Live Poster:** [View Project](https://deepak09-design.github.io/aws-prometheus-grafana-monitoring/)

---

<p align="center">
  <strong>Building practical cloud projects. Learning through implementation. Growing with DevOps.</strong>
</p>