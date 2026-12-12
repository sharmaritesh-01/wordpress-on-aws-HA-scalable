# Security and Monitoring

## Network security

The VPC uses separate public and private subnet tiers. The intended traffic boundaries are:

| Source | Destination | Port / protocol | Purpose |
|---|---|---|---|
| Internet clients | Application Load Balancer | TCP 80 / HTTP | Website access |
| ALB security group | WordPress EC2 security group | Application listener port | Forward application requests |
| WordPress EC2 security group | RDS security group | TCP 3306 | MySQL connectivity |
| Administrator | AWS Systems Manager | AWS service connectivity | Session Manager access |

Security-group references should be preferred over broad source CIDRs for tier-to-tier communication. The exact inbound application rule should match the listener and target-group configuration in use.

## Identity and access management

The EC2 instance profile was configured with:

- `AmazonSSMManagedInstanceCore` to support Systems Manager managed-instance functionality.
- `CloudWatchAgentServerPolicy` was also attached as part of the instance role configuration.

An attached policy is not proof that a corresponding agent is installed or sending telemetry. Verify agent installation, configuration, and successful delivery separately.

For ongoing administration:
- Use IAM roles rather than long-lived access keys on instances.
- Grant administrators only the permissions required for their responsibilities.
- Avoid public SSH access where Session Manager is available.
- Do not store credentials in source control, shell history, or application logs.

## Database access

The RDS MySQL security group was configured to accept TCP 3306 from the WordPress EC2 security group. The database should not have a public inbound rule for general internet sources.

Use a secret-management solution for database credentials. If a password has been exposed during development, rotate it and update the application configuration securely.

## Monitoring

The project used the following components on the original WordPress EC2 instance:

- **Node Exporter:** Exposes host-level metrics.
- **Prometheus:** Scrapes and stores metrics.
- **Grafana:** Visualizes metrics through dashboards.
- **Node Exporter Full:** Grafana dashboard ID 1860.

This setup provided a practical introduction to infrastructure monitoring. It was not a highly available monitoring tier because the monitoring services shared the lifecycle of the original application instance.

## Production hardening recommendations

1. Terminate TLS at the ALB using an ACM certificate and redirect HTTP to HTTPS.
2. Keep RDS private and restrict database ingress to the application security group.
3. Use AWS Systems Manager for access and review IAM permissions periodically.
4. Store application secrets in AWS Secrets Manager or Systems Manager Parameter Store with appropriate access controls.
5. Move monitoring to an independent service or dedicated monitoring tier.
6. Configure alerting for host health, application availability, database health, and capacity.
7. Define log retention, backup retention, and recovery objectives.
8. Review security-group rules and remove unused ingress and egress permissions.
