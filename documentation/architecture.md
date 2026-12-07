# AWS Prometheus and Grafana Monitoring Architecture

## 1. Introduction

This document explains the architecture and monitoring workflow of the AWS Infrastructure Monitoring and Alerting project.

The solution uses Prometheus to collect and evaluate metrics, Grafana to visualize infrastructure performance, and Alertmanager to route notifications to Slack.

## 2. Architecture Diagram

```mermaid
flowchart TB
    subgraph AWS["AWS Cloud Environment"]
        subgraph APP["Application / Target EC2 - Ubuntu"]
            SYS["Linux System Metrics"]
            NE1["Node Exporter"]
            SYS --> NE1
        end

        subgraph MON["Monitoring EC2 - Ubuntu"]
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

    AM -->|"Alert Notifications"| SLACK["Slack"]
    ADMIN["Administrator"] -->|"Dashboard Access"| GRAF
```

## 3. Infrastructure Components

### Amazon EC2
Provides the virtual servers used to host the monitoring environment.

### Ubuntu Linux
Operating system for the EC2 instances and monitoring services.

### Node Exporter
Exposes Linux system metrics, including CPU, memory, filesystem, and other host-level metrics.

### Prometheus
Scrapes configured exporter endpoints, stores time-series metrics, and evaluates alerting rules.

### Grafana
Connects to Prometheus as a data source and displays metrics through dashboards.

### Alertmanager
Receives alerts from Prometheus and manages grouping, routing, and notification delivery.

### Slack
Receives notifications routed by Alertmanager.

## 4. EC2 Instance Design

### Application / Target EC2
- Runs Ubuntu Linux.
- Runs Node Exporter.
- Exposes system metrics for Prometheus scraping.
- Is monitored by the centralized monitoring server.

### Monitoring EC2
- Runs Prometheus.
- Runs Grafana.
- Runs Alertmanager.
- Runs Node Exporter for its own host metrics.
- Acts as the centralized monitoring server.

## 5. Monitoring Data Flow

1. Node Exporter collects system-level metrics from Linux.
2. Prometheus periodically scrapes configured Node Exporter endpoints.
3. Prometheus stores the collected time-series metrics.
4. Grafana queries Prometheus to display monitoring dashboards.
5. Prometheus evaluates configured alerting rules.
6. Matching alerts are sent to Alertmanager.
7. Alertmanager routes notifications to the configured Slack destination.

## 6. Prometheus Alert Rules

| Alert | Condition | Purpose |
|---|---|---|
| HighCPUUsage | CPU usage above 80% | Detects high CPU utilization |
| HighMemoryUsage | Memory usage above 85% | Detects high memory utilization |
| HighDiskUsage | Disk usage above 85% | Detects high disk utilization |
| EC2ServerDown | Monitoring target unavailable | Detects an unavailable scrape target |

The exact alert state depends on the Prometheus expression, evaluation interval, and any configured `for` duration.

### Alert Lifecycle
- **Inactive:** The alert condition is not currently met.
- **Pending:** The condition is met, but its configured waiting duration has not completed.
- **Firing:** The condition has remained true for the required duration.

## 7. Grafana Dashboard

Grafana uses Prometheus as its data source. The dashboard is used to visualize Linux host metrics such as:
- CPU utilization
- Memory utilization
- Disk and filesystem utilization
- System performance
- Node Exporter metrics

## 8. Alertmanager and Slack Integration

1. Prometheus evaluates alert rules.
2. Prometheus sends firing alerts to Alertmanager.
3. Alertmanager processes alerts using its configured routing and receiver settings.
4. Alertmanager sends notifications to the configured Slack channel.

The Slack webhook URL must be stored securely and must never be committed to the GitHub repository.

## 9. Network and Security Considerations

Common default service ports:

| Service | Default Port |
|---|---:|
| Grafana | 3000 |
| Prometheus | 9090 |
| Alertmanager | 9093 |
| Node Exporter | 9100 |

Security recommendations:
- Allow Node Exporter access only from the monitoring server.
- Restrict Prometheus and Alertmanager access to trusted sources.
- Avoid exposing monitoring interfaces directly to the public internet.
- Use secure credentials and HTTPS where appropriate.
- Never commit passwords, tokens, or webhook URLs to source control.
- Apply least-privilege access to AWS resources.

Actual Security Group rules should match the deployed network configuration.

## 10. Validation and Testing

The implementation was validated through:
- Checking EC2 instance availability.
- Verifying Prometheus monitoring targets.
- Reviewing configured Prometheus alert rules.
- Observing a `HighCPUUsage` alert in the pending state during testing.
- Viewing Node Exporter metrics in Grafana.
- Verifying Slack alert notifications.

Screenshots in the repository document these testing stages. They represent separate points in time and should not be interpreted as all alerts firing simultaneously.

## 11. Future Enhancements

- AWS CloudWatch integration
- Terraform-based infrastructure provisioning
- Centralized log management
- Application-level monitoring
- HTTPS and authentication for monitoring interfaces
- Advanced alert routing and notification policies

---

**Architecture Summary:** AWS EC2 + Ubuntu + Node Exporter + Prometheus + Grafana + Alertmanager + Slack.
