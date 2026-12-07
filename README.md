# AWS Infrastructure Monitoring & Alerting with Prometheus and Grafana

![AWS](https://img.shields.io/badge/AWS-EC2-orange?logo=amazonaws)
![Prometheus](https://img.shields.io/badge/Monitoring-Prometheus-E6522C?logo=prometheus)
![Grafana](https://img.shields.io/badge/Dashboard-Grafana-F46800?logo=grafana)
![Alertmanager](https://img.shields.io/badge/Alerting-Alertmanager-red)
![Linux](https://img.shields.io/badge/OS-Ubuntu-E95420?logo=ubuntu)
![Status](https://img.shields.io/badge/Project-Completed-success)

A hands-on AWS infrastructure monitoring and alerting project using **Amazon EC2, Ubuntu, Prometheus, Node Exporter, Grafana, Alertmanager, and Slack**.

This project demonstrates centralized Linux server monitoring, metrics collection, dashboard visualization, alert rule configuration, and Slack notification integration.

---

## Project Overview

Monitoring infrastructure is essential for maintaining server availability, performance, and reliability.

This project uses two Ubuntu EC2 instances to build a centralized monitoring environment. The solution collects system metrics, evaluates alert conditions, visualizes infrastructure performance, and delivers notifications through Slack.

## Architecture

```mermaid
flowchart TB
    subgraph AWS["AWS Cloud"]
        subgraph APP["Application / Target EC2"]
            SYS["Linux System Metrics"]
            NE1["Node Exporter"]
            SYS --> NE1
        end

        subgraph MON["Monitoring EC2"]
            PROM["Prometheus"]
            GRAF["Grafana"]
            AM["Alertmanager"]
            RULES["Prometheus Alert Rules"]
            NE2["Node Exporter"]
            NE2 --> PROM
            PROM --> RULES
            PROM --> GRAF
            RULES --> AM
        end

        NE1 -->|"Metrics Scraping"| PROM
    end

    AM -->|"Notifications"| SLACK["Slack Channel"]
    USER["Administrator"] --> GRAF
```

For more detail, see [Architecture Documentation](documentation/architecture.md).

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud infrastructure |
| Ubuntu Linux | Operating system |
| Node Exporter | System metrics collection |
| Prometheus | Metrics scraping and alert evaluation |
| Grafana | Monitoring dashboards |
| Alertmanager | Alert management and routing |
| Slack | Alert notifications |
| Git | Version control |
| GitHub | Source code and documentation |

## Infrastructure Setup

The project uses two Ubuntu EC2 instances.

### Application / Target EC2
- Ubuntu Linux server
- Node Exporter installed
- Exposes system metrics
- Monitored by the Prometheus server

### Monitoring EC2
- Ubuntu Linux server
- Prometheus
- Grafana
- Alertmanager
- Node Exporter

This instance acts as the centralized monitoring server.

## Monitoring Features

- CPU utilization monitoring
- Memory utilization monitoring
- Disk utilization monitoring
- Monitoring target availability
- Centralized Grafana dashboard
- Prometheus alert rule evaluation
- Alertmanager notification routing
- Slack alert integration

## Prometheus Alert Rules

| Alert Name | Condition | Description |
|---|---|---|
| HighCPUUsage | CPU usage above 80% | Detects high CPU utilization |
| HighMemoryUsage | Memory usage above 85% | Detects high memory utilization |
| HighDiskUsage | Disk usage above 85% | Detects high disk utilization |
| EC2ServerDown | Target unavailable | Detects an unavailable monitoring target |

Prometheus evaluates the configured alert conditions and sends matching alerts to Alertmanager. Actual firing depends on the expression, evaluation interval, and any configured `for` duration.

## Project Screenshots

### 1. Prometheus Alert Rules
![Prometheus Alert Rules](screenshots/01-prometheus-alert-rules.png)

### 2. Prometheus High CPU Alert
Example of the `HighCPUUsage` alert in a pending state during testing.

![Prometheus High CPU Alert](screenshots/02-prometheus-high-cpu-pending.png)

### 3. Grafana Monitoring Dashboard
![Grafana Dashboard](screenshots/03-grafana-node-exporter-dashboard.png)

### 4. Slack Alert Notifications
![Slack Notifications](screenshots/04-slack-alert-notifications.png)

### 5. AWS EC2 Instances
![AWS EC2 Instances](screenshots/05-aws-ec2-instances.png)

*Screenshots were captured during different testing stages and represent their respective states at the time of capture.*

## Implementation Workflow

1. Created Ubuntu EC2 instances in AWS.
2. Installed Node Exporter on the monitored instances.
3. Installed and configured Prometheus.
4. Added Node Exporter targets to Prometheus.
5. Configured Prometheus alerting rules.
6. Installed Grafana.
7. Configured Prometheus as the Grafana data source.
8. Created monitoring dashboards.
9. Configured Alertmanager.
10. Integrated Alertmanager with Slack.
11. Tested monitoring targets, alert evaluation, and notification delivery.

## Repository Structure

```text
aws-prometheus-grafana-monitoring/
├── screenshots/
│   ├── 01-prometheus-alert-rules.png
│   ├── 02-prometheus-high-cpu-pending.png
│   ├── 03-grafana-node-exporter-dashboard.png
│   ├── 04-slack-alert-notifications.png
│   └── 05-aws-ec2-instances.png
├── documentation/
│   └── architecture.md
├── .gitignore
└── README.md
```

## Key Learning Outcomes

- AWS EC2 provisioning and management
- Linux server administration
- Prometheus configuration and metrics collection
- Node Exporter installation and configuration
- Grafana dashboard creation
- Prometheus alert rule configuration
- Alertmanager setup and notification routing
- Slack integration for monitoring alerts
- Infrastructure troubleshooting and monitoring

## Security Best Practices

- Restrict monitoring ports through AWS Security Groups.
- Allow Node Exporter access only from trusted monitoring servers.
- Avoid exposing monitoring interfaces publicly without authentication.
- Store Slack webhook URLs securely.
- Never commit passwords, tokens, or secrets to GitHub.
- Follow least-privilege access principles.

## Future Enhancements

- AWS CloudWatch integration
- Terraform-based infrastructure provisioning
- Centralized log monitoring
- Application-level monitoring
- HTTPS and authentication for monitoring interfaces
- Advanced alert routing and notification policies

## Author

**Deepak Gouda**

Aspiring AWS Cloud & DevOps Engineer

- GitHub: [Deepak09-design](https://github.com/Deepak09-design)
- LinkedIn: [Deepak Gouda](https://www.linkedin.com/in/deepak-gouda-38805731a/)

---

**Project Focus:** AWS | EC2 | Linux | Prometheus | Grafana | Node Exporter | Alertmanager | Slack | Infrastructure Monitoring
