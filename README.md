# AWS Prometheus & Grafana Monitoring and Alerting

<p align="center">
  <strong>Real-Time Infrastructure Monitoring | Metrics Collection | Automated Alerting</strong>
</p>

<p align="center">
  AWS EC2 • Prometheus • Grafana • Node Exporter • Alertmanager • Slack
</p>

## 🌐 Interactive Project Poster

Explore the visual project presentation:

[**View AWS Monitoring & Alerting Poster**](docs/AWS%20Monitoring%20%26%20Alerting%20Poster.html)

## 📌 Project Overview

This project implements an infrastructure monitoring and alerting solution using AWS EC2, Prometheus, Grafana, Node Exporter and Alertmanager.

Two EC2 instances are used:
- Application Server – monitored Linux application server.
- Monitoring Server – runs Prometheus, Grafana and Alertmanager.

The solution collects system metrics, visualizes infrastructure health and routes configured alerts to Slack.

## 🏗️ Architecture

```text
             AWS CLOUD
                 |
       ---------------------
       |                   |
 Application EC2      Monitoring EC2
       |                   |
 Node Exporter        Node Exporter
       |                   |
       +-------> Prometheus
                     |
              Alert Evaluation
                 /       \
             Grafana   Alertmanager
                           |
                         Slack
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud infrastructure |
| Ubuntu Linux | Server operating system |
| Node Exporter | System metrics exporter |
| Prometheus | Metrics collection and alert evaluation |
| Grafana | Monitoring dashboards |
| Alertmanager | Alert routing and management |
| Slack | Alert notifications |

## 🚨 Configured Alert Rules

| Alert | Condition |
|---|---|
| HighCPUUsage | CPU utilization above 80% |
| HighMemoryUsage | Memory utilization above 85% |
| HighDiskUsage | Disk utilization above 85% |
| EC2ServerDown | Monitoring target unavailable |

## 📸 Project Screenshots

### Prometheus Alert Rules
![Prometheus Alert Rules](screenshots/01-prometheus-alert-rules.png)

### High CPU Alert
![Prometheus CPU Alert](screenshots/02-prometheus-high-cpu-pending.png)

### Grafana Dashboard
![Grafana Dashboard](screenshots/03-grafana-node-exporter-dashboard.png)

### Slack Notifications
![Slack Notifications](screenshots/04-slack-alert-notifications.png)

### AWS EC2 Instances
![AWS EC2 Instances](screenshots/05-aws-ec2-instances.png)

## 📚 Documentation

- [Architecture Documentation](documentation/architecture.md)
- [HTML Project Poster](docs/AWS%20Monitoring%20%26%20Alerting%20Poster.html)

## 🎯 Skills Demonstrated

- AWS EC2 infrastructure management
- Linux server administration
- Prometheus configuration
- Node Exporter integration
- Grafana dashboard monitoring
- Alertmanager configuration
- Slack notification integration
- Infrastructure troubleshooting

## 👨‍💻 Author

**Deepak Gouda**

DevOps | AWS Cloud | Infrastructure Monitoring

GitHub: [Deepak09-design](https://github.com/Deepak09-design)

---

Built as a hands-on AWS Cloud and DevOps monitoring project.
