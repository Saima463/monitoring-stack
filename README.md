# Monitoring Stack

Production-ready monitoring and alerting stack using Prometheus, Grafana, Alertmanager, and the ELK Stack, deployable via Docker Compose or Kubernetes.

## Stack

| Tool | Purpose |
|---|---|
| Prometheus | Metrics collection and storage |
| Grafana | Dashboards and visualization |
| Alertmanager | Alert routing (Slack, PagerDuty, email) |
| Node Exporter | Host-level metrics (CPU, RAM, disk) |
| Elasticsearch | Log aggregation and storage |
| Logstash | Log ingestion and processing |
| Kibana | Log visualization and search |

## Dashboards Included

- **Infrastructure Overview** — CPU, memory, disk, network per node
- **Kubernetes Cluster** — Pod health, resource usage, deployments
- **Application Metrics** — Request rate, error rate, latency (RED method)
- **AWS CloudWatch** — EC2, RDS, ALB metrics

## Quick Start (Docker Compose)

```bash
# Clone repo
git clone https://github.com/Saima463/monitoring-stack

# Start the stack
docker compose up -d

# Access Grafana at http://localhost:3000
# Default: admin / admin
```

## Kubernetes Deployment

```bash
# Deploy monitoring namespace and stack
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/prometheus/
kubectl apply -f k8s/grafana/
kubectl apply -f k8s/alertmanager/
```

## Alerting Rules

- CPU usage > 80% for 5 minutes
- Memory usage > 90% for 5 minutes
- Pod restart count > 3 in 10 minutes
- HTTP error rate > 5% for 2 minutes
- Disk usage > 85%

## Results

- 40% improvement in incident response time
- Full observability across AWS EC2, EKS, RDS, and application layers
