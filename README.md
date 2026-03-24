# Observed-IaC: Production-Ready Observability Framework

[![Terraform](https://img.shields.io/badge/Terraform-%E2%89%A5%201.0-7B42BC?logo=terraform)](https://www.terraform.io/)
[![AWS](https://img.shields.io/badge/AWS-Ready-%232F9812?logo=amazon-aws)](https://aws.amazon.com/)
[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)](https://grafana.com/)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=github-actions)](https://github.com/features/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Production-grade Terraform module that provisions a full observability stack — **Prometheus**, **Alertmanager**, and **Grafana** — on AWS EC2 with S3-backed configuration management and Let's Encrypt TLS.

---

## The Crux

| Problem | Solution | Novelty |
|---------|----------|---------|
| Manual monitoring setup is fragile and lacks version control | A fully automated, S3-backed IaC framework that provisions a self-healing monitoring stack in < 5 mins | Zero-touch SSL (Let's Encrypt), S3-synchronized config (no re-provisions needed), and architected for Agentic-AI maintenance |

---

## Visual Architecture

```mermaid
graph TD
  Internet((Internet)) --> SG[Security Group: 80/443]
  subgraph AWS Cloud
    SG --> EC2_P[Prometheus Node]
    SG --> EC2_A[Alertmanager Node]
    SG --> EC2_G[Grafana Node]
    EC2_P & EC2_A & EC2_G --> S3[(S3 Config Bucket)]
    EC2_P & EC2_A & EC2_G --> IAM[IAM Role: Least Privilege]
  end
  EC2_G --> Dashboards[Interactive Dashboards]
```

---

## Features

### 🔒 Security
- **IAM least-privilege** — scoped S3/EC2/CloudWatch read access
- **HTTPS** — automatic TLS via Let's Encrypt (certbot)
- **Optional SSM** — AWS Session Manager for SSH-free access

### ⚡ Reliability
- **S3-backed config** — sync configuration without re-provisioning
- **t2.nano optimization** — cost-effective instance sizing

### 🤖 Automation
- **GitHub Actions CI** — `terraform fmt`, `validate`, and `tflint` on every PR
- **Terraform CI** — automated infrastructure testing and validation

---

## Quick Start

### Requirements

| Tool | Version |
|------|---------|
| Terraform | >= 1.0 |
| AWS Provider | ~> 5.0 |
| AWS CLI | any |

### Configuration (S3)

Sync your config to S3 before or after provisioning:

```
config/
  alertmanager/
    alertmanager.yml
  grafana/
    grafana.ini
    provisioning/datasources/datasource.yml
  prometheus/
    prometheus.yml
    rules.yml
```

```bash
aws s3 sync config/ s3://my-monitoring-config/
```

---

## Security Notes

- `password` is marked `sensitive = true` — never appears in plan output
- IAM roles grant only the minimum required permissions
- Security groups restrict inbound to HTTP/HTTPS; internal traffic uses port 3000
- `.tfvars` files are gitignored by default

---

## Contributing

PRs welcome. Please run `terraform fmt` and ensure `terraform validate` passes before opening a pull request.

---

## License

MIT

---

# Technical Documentation

## Usage

```hcl
provider "aws" {
  region = "us-east-1"
}

module "monitoring" {
  source = "github.com/DastanZar/terraform-prometheus-grafana"

  hostname_prometheus   = "prometheus.example.com"
  hostname_alertmanager = "alertmanager.example.com"
  hostname_grafana      = "grafana.example.com"

  config_bucket_name  = "my-monitoring-config"
  password            = var.monitoring_password
  letsencrypt_email   = "admin@example.com"
}
```

Initialise and apply:

```bash
terraform init
terraform plan -var-file=terraform.tfvars
terraform apply
```

## Variables

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `hostname_prometheus` | Prometheus FQDN | — | Yes |
| `hostname_alertmanager` | Alertmanager FQDN | — | Yes |
| `hostname_grafana` | Grafana FQDN | — | Yes |
| `config_bucket_name` | S3 bucket name | — | Yes |
| `password` | Web UI password (sensitive) | — | Yes |
| `letsencrypt_email` | Let's Encrypt email | — | Yes |
| `instance_type_prometheus` | EC2 instance type | `t2.nano` | No |
| `instance_type_alertmanager` | EC2 instance type | `t2.nano` | No |
| `instance_type_grafana` | EC2 instance type | `t2.nano` | No |
| `key_name` | EC2 key pair name | `""` | No |
| `allow_session_manager` | Enable SSM access | `false` | No |

## Outputs

| Output | Description |
|--------|-------------|
| `public_ip_prometheus` | Prometheus public IP |
| `public_ip_alertmanager` | Alertmanager public IP |
| `public_ip_grafana` | Grafana public IP |
| `private_ip_prometheus` | Prometheus private IP |
| `private_ip_alertmanager` | Alertmanager private IP |
| `private_ip_grafana` | Grafana private IP |
