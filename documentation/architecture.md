# AWS Monitoring Project Architecture

## Infrastructure

This project uses two Ubuntu EC2 instances.

### Application EC2
- Node Exporter
- Collects server metrics
- Private IP: 10.0.0.59

### Monitoring EC2
- Prometheus
- Grafana
- Alertmanager
- Node Exporter
- Private IP: 10.0.1.211

## Monitoring Workflow

1. Node Exporter collects server metrics.
2. Prometheus scrapes metrics from both EC2 instances.
3. Grafana visualizes infrastructure metrics.
4. Prometheus evaluates alert rules.
5. Alertmanager receives firing alerts.
6. Alertmanager sends notifications to Slack.

## Alert Rules

- HighCPUUsage
- HighMemoryUsage
- HighDiskUsage
- EC2ServerDown

## Technologies

- AWS EC2
- Ubuntu Linux
- Prometheus
- Grafana
- Node Exporter
- Alertmanager
- Slack
- Git
- GitHub

## Security

- Slack webhook stored separately on EC2.
- AWS credentials are not committed.
- Private SSH keys are not committed.
