# AWS Infrastructure Monitoring and Alerting

## Project Overview

An AWS-based infrastructure monitoring project using Prometheus, Grafana, Node Exporter, and Alertmanager to monitor two Ubuntu EC2 instances and send alert notifications to Slack.

## Architecture

This project uses two AWS EC2 instances.

### Application Server
- Ubuntu EC2
- Node Exporter
- Private IP: 10.0.0.59

### Monitoring Server
- Ubuntu EC2
- Prometheus
- Grafana
- Alertmanager
- Node Exporter
- Private IP: 10.0.1.211

## Monitoring Workflow

1. Node Exporter collects system metrics.
2. Prometheus collects metrics from both EC2 instances.
3. Grafana displays monitoring dashboards.
4. Prometheus evaluates alert rules.
5. Alertmanager processes alerts.
6. Alertmanager sends notifications to Slack.

## Technologies Used

- AWS EC2
- Ubuntu Linux
- Prometheus
- Grafana
- Node Exporter
- Alertmanager
- Slack
- Git and GitHub

## Monitoring Features

- CPU utilization monitoring
- Memory utilization monitoring
- Disk utilization monitoring
- EC2 server availability monitoring
- Grafana infrastructure dashboard
- Prometheus alert rules
- Slack notification integration

## Alert Rules

| Alert | Condition |
|---|---|
| HighCPUUsage | CPU usage above 80% |
| HighMemoryUsage | Memory usage above 85% |
| HighDiskUsage | Disk usage above 85% |
| EC2ServerDown | Node Exporter target is down |

## Repository Structure

```text
AWS-Monitoring-Project/
├── alertmanager/
│   └── alertmanager.yml
├── documentation/
│   └── architecture.md
├── grafana/
│   └── dashboard-notes.md
├── prometheus/
│   ├── prometheus.yml
│   └── rules/
│       └── alerts.yml
├── screenshots/
└── .gitignore
