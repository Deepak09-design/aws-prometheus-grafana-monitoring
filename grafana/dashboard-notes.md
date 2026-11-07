# AWS EC2 Infrastructure Monitoring Dashboard

## Overview
Grafana is used to visualize infrastructure metrics collected by Prometheus.

## Data Source
- Type: Prometheus
- URL: http://localhost:9090

## Dashboard Panels
1. CPU Usage
2. Memory Usage
3. Disk Usage
4. Server Availability
5. Node Exporter Metrics

## Infrastructure
- Application EC2
- Monitoring EC2

## Access
Grafana runs on the monitoring EC2 instance.
Default port: 3000

## Security
Never store Grafana usernames, passwords or credentials in GitHub.
