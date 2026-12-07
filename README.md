# AWS Infrastructure Monitoring & Alerting

<h3 align="center">Monitor Infrastructure. Visualize Performance. Detect Issues. Automate Alerts.</h3>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-EC2-orange?logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Prometheus-Metrics-E6522C?logo=prometheus&logoColor=white" />
  <img src="https://img.shields.io/badge/Grafana-Dashboards-F46800?logo=grafana&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-Ubuntu-E95420?logo=ubuntu&logoColor=white" />
  <img src="https://img.shields.io/badge/Alertmanager-Alert_Routing-red" />
  <img src="https://img.shields.io/badge/Slack-Notifications-4A154B?logo=slack&logoColor=white" />
</p>

---

## About the Project

A hands-on AWS monitoring project designed to monitor Linux server infrastructure, visualize system performance and deliver automated alerts.

The solution uses **two Amazon EC2 instances** with Prometheus, Grafana, Node Exporter and Alertmanager to create a centralized infrastructure monitoring environment.

**The goal:** Identify infrastructure issues, understand system performance and receive timely notifications before problems affect application availability.

## Architecture

<p align="center">
  <img src="https://img.shields.io/badge/INFRASTRUCTURE-AWS%20CLOUD-orange?style=for-the-badge&logo=amazonaws&logoColor=white" />
</p>

```text
                         AWS CLOUD
                             |
              +--------------+--------------+
              |                             |
       APPLICATION SERVER             MONITORING SERVER
           EC2 INSTANCE                   EC2 INSTANCE
              |                             |
         Node Exporter                 Prometheus
              |                             |
              +------- Metrics ------------+
                                            |
                               +------------+------------+
                               |                         |
                            Grafana                 Alertmanager
                               |                         |
                         Dashboards                Alert Routing
                                                         |
                                                       Slack
                                                    Notifications
```

### How It Works

| Stage | Component | Function |
|---|---|---|
| 01 | Node Exporter | Exposes Linux system metrics |
| 02 | Prometheus | Collects and stores metrics |
| 03 | PromQL | Queries and evaluates metrics |
| 04 | Grafana | Displays infrastructure dashboards |
| 05 | Alertmanager | Routes and manages alerts |
| 06 | Slack | Delivers alert notifications |

---

## Project Implementation

### 01 — AWS Infrastructure

Two EC2 instances separate the application environment from the monitoring environment.

![AWS EC2 Instances](screenshots/05-aws-ec2-instances.png)

### 02 — Prometheus Alert Rules

Configured monitoring rules to identify infrastructure performance issues.

![Prometheus Alert Rules](screenshots/01-prometheus-alert-rules.png)

### 03 — CPU Alert Monitoring

Observe CPU utilization and Prometheus alert states.

![High CPU Alert](screenshots/02-prometheus-high-cpu-pending.png)

### 04 — Grafana Dashboard

Visualize Linux server performance and system metrics through Grafana.

![Grafana Dashboard](screenshots/03-grafana-node-exporter-dashboard.png)

### 05 — Slack Notifications

Alertmanager routes configured notifications to Slack.

![Slack Notifications](screenshots/04-slack-alert-notifications.png)

---

## Monitoring & Alerting

The project covers the following infrastructure monitoring conditions:

| Alert | Purpose |
|---|---|
| HighCPUUsage | Detect high CPU utilization |
| HighMemoryUsage | Detect high memory utilization |
| HighDiskUsage | Detect high disk utilization |
| EC2ServerDown | Detect unavailable monitoring targets |

### Example Prometheus Query

```promql
100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100
```

This PromQL expression calculates CPU utilization from idle CPU time.

Example threshold condition:

```promql
100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100 > 85
```

This checks whether CPU utilization exceeds 85%.

### Alert Lifecycle

```text
Metric Collection
       |
       v
Prometheus Evaluation
       |
       v
Alert Condition Met
       |
       v
Alertmanager
       |
       v
Slack Notification
```

---

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud | AWS EC2 |
| Operating System | Ubuntu Linux |
| Metrics Exporter | Node Exporter |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Alert Management | Alertmanager |
| Notifications | Slack |
| Query Language | PromQL |

---

## Security Considerations

- Restrict SSH access to trusted IP addresses.
- Allow metrics traffic only from authorized monitoring servers.
- Protect Grafana and Prometheus interfaces.
- Avoid exposing monitoring services directly to the public internet.
- Never commit passwords, access keys or Slack webhook URLs to GitHub.

---

## Interactive Project Presentation

Explore the animated HTML presentation of the AWS infrastructure, monitoring pipeline, performance metrics and alert notification workflow.

<p align="center">
  <a href="https://deepak09-design.github.io/aws-prometheus-grafana-monitoring/">
    <img src="https://img.shields.io/badge/VIEW-INTERACTIVE%20PROJECT%20POSTER-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" />
  </a>
</p>

[Open HTML Poster Source](docs/AWS%20Monitoring%20%26%20Alerting%20Poster.html)

---

## Repository Structure

```text
aws-prometheus-grafana-monitoring/
│
├── docs/
│   └── AWS Monitoring & Alerting Poster.html
│
├── documentation/
│   └── architecture.md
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

---

## Key Skills Demonstrated

- AWS EC2 infrastructure management
- Linux administration
- Server performance monitoring
- Prometheus configuration and metrics collection
- Node Exporter integration
- PromQL queries
- Grafana dashboards
- Alertmanager configuration
- Slack notification integration
- Infrastructure troubleshooting

---

## About Me

**Deepak Gouda**

Aspiring AWS Cloud & DevOps Engineer

GitHub: [@Deepak09-design](https://github.com/Deepak09-design)

---

<p align="center">
  <strong>MONITORING • VISIBILITY • RELIABILITY • AUTOMATION</strong>
  <br/>
  <sub>Built using AWS and open-source monitoring technologies.</sub>
</p>