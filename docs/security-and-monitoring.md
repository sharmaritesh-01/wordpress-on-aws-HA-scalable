# Security and Monitoring

## Network security

The project uses a custom VPC with public and private subnet tiers. The intended traffic boundaries are:

| Source | Destination | Port / protocol | Purpose |
|---|---|---|---|
| Internet clients | Application Load Balancer | TCP 80 / HTTP | Public website access |
| ALB security group | WordPress EC2 security group | Configured application port | Forward web requests |
| WordPress EC2 security group | RDS security group | TCP 3306 | MySQL database connectivity |
| Managed EC2 instance | Systems Manager endpoints | HTTPS / TCP 443 | Session Manager and Systems Manager communication |

Use security-group references for communication between tiers wherever possible. Avoid broad inbound rules for application administration or database access. The application rule must match the listener and target-group port actually configured.

## IAM and instance administration

The EC2 instance profile included:

- `AmazonSSMManagedInstanceCore` to support Systems Manager managed-instance functionality.
- `CloudWatchAgentServerPolicy` as part of the instance role configuration.

AWS Systems Manager Session Manager was used for administrative shell access. This avoids depending on an inbound public SSH rule for routine administration.

An attached IAM policy is not evidence that an agent is installed or publishing data. CloudWatch Agent installation and telemetry delivery must be checked independently before claiming CloudWatch monitoring.

Recommended operational practices:

- Prefer IAM roles over long-lived AWS access keys on EC2 instances.
- Grant only the permissions required for each workload and administrator.
- Use Session Manager where possible instead of exposing SSH.
- Keep credentials out of source control, shell history and application logs.

## Amazon RDS for MySQL security

WordPress uses Amazon RDS for MySQL as its database backend.

- The application connects to RDS over TCP port 3306.
- The RDS security group permits MySQL traffic from the WordPress EC2 security group.
- Do not expose the database to unrestricted internet sources.
- Keep the RDS endpoint and database credentials out of public documentation.
- Store credentials in an appropriate secret-management service and restrict access to them.

The repository does not publish database passwords, usernames, endpoint values or other sensitive configuration.

## Monitoring architecture

The project used the following monitoring components on the original WordPress EC2 instance:

| Component | Role |
|---|---|
| Node Exporter | Exposes host-level metrics |
| Prometheus | Scrapes and stores metrics |
| Grafana | Visualizes metrics through dashboards |

The Node Exporter Full dashboard (Grafana dashboard ID 1860) was used to view host metrics.

### Monitoring screenshots

**Prometheus graph**

![Prometheus graph dashboard](../screenshots/Prometheus__graph_dashboard.png)

**Grafana dashboard**

![Grafana dashboard](../screenshots/Grafana_dashboard.png)

This setup provided practical infrastructure observability. It was not a highly available monitoring tier because Prometheus and Grafana shared the lifecycle of the original application instance.

## Screenshot and endpoint hygiene

The committed monitoring screenshots were captured from the project environment and visibly contain a public host address and direct HTTP monitoring URLs. Treat these as historical evidence, not as recommended exposure.

Before sharing the repository publicly, replace the screenshots with sanitized versions that conceal public IP addresses, hostnames and direct service URLs. Restrict Prometheus and Grafana to trusted networks or access them through an authenticated, controlled path; do not expose their web interfaces directly to the public internet.

## Production security improvements

1. Configure TLS termination on the ALB with an AWS Certificate Manager certificate and redirect HTTP traffic to HTTPS.
2. Keep RDS private and restrict inbound MySQL access to the application security group.
3. Use Systems Manager for administration and review IAM permissions regularly.
4. Store database credentials in AWS Secrets Manager or Systems Manager Parameter Store with least-privilege access.
5. Review security-group rules and remove unused ingress and egress permissions.
6. Define backup retention, log retention and recovery objectives.
7. Move monitoring to an independent host or managed service if monitoring must remain available during application-host failure.
8. Configure and test alerts for application availability, EC2 health, database health and capacity.
