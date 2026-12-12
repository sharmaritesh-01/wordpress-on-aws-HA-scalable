# Deployment and Validation Notes

This document records the major deployment stages and the validation observations from the project. It is a reproducible high-level runbook, not a dump of account-specific configuration or secrets.

## 1. Network foundation

- Selected AWS Region: `ap-south-1` (Mumbai).
- Created a VPC with CIDR `10.0.0.0/16`.
- Planned public and private subnet tiers across two Availability Zones.
- Used route tables and security groups to control traffic between the internet-facing load balancer, application instances, and database.

**Design intent:** Public-facing traffic enters through the ALB. Application and database components are not intended to be exposed directly to the public internet.

## 2. Database tier

- Provisioned Amazon RDS for MySQL.
- Configured database connectivity for the WordPress application tier.
- Allowed inbound MySQL traffic on TCP 3306 from the application EC2 security group.

Database passwords and endpoint values are deliberately not included in this repository. Store credentials securely and rotate any credential that may have been exposed during development.

## 3. WordPress compute tier

- Prepared EC2 instances running WordPress with Apache and PHP.
- Created a launch template for Auto Scaling launches.
- Configured an Auto Scaling group with:
  - Minimum capacity: 1
  - Desired capacity: 1
  - Maximum capacity: 2
- Registered the application instances with the ALB target group.

The original EC2 instance and an instance launched by the Auto Scaling group were both observed as healthy in the target group during validation.

## 4. Load balancing

- Created an internet-facing Application Load Balancer.
- Configured an HTTP listener on port 80.
- Forwarded requests to the WordPress target group.
- Configured the target health check path as `/`.

HTTPS was not configured as part of the recorded implementation. Do not treat the HTTP listener as suitable for production credentials or user sessions.

## 5. Secure administration

- Attached an EC2 IAM instance profile with `AmazonSSMManagedInstanceCore`.
- Configured Systems Manager interface VPC endpoints for private service connectivity.
- Used Session Manager for administrative shell access.

The instance profile also included `CloudWatchAgentServerPolicy`; attaching this policy alone does not demonstrate that the CloudWatch Agent was installed, configured, or successfully publishing metrics and logs.

## 6. Monitoring setup

Prometheus, Grafana, and Node Exporter were installed on the original WordPress EC2 instance. Grafana was used with the Node Exporter Full dashboard (dashboard ID 1860).

Because these services were hosted on the original application instance, monitoring availability was tied to that host. This was a project implementation choice, not an independent monitoring architecture.

## 7. Validation observations

| Check | Recorded observation |
|---|---|
| WordPress home page | Root path `/` returned HTTP 200 |
| WordPress login page | `/wp-login.php` returned HTTP 200 |
| ALB target health | Original EC2 and Auto Scaling EC2 were both healthy at the time checked |
| Session Manager | Used for administrative access |
| Host monitoring | Prometheus, Grafana, and Node Exporter configured on original EC2 |

### Tests not confirmed

- An EC2 termination / Auto Scaling replacement exercise was not confirmed as completed.
- Multi-instance consistency of WordPress uploads and media was not validated.
- HTTPS/TLS configuration was not completed.
- Independent monitoring failover was not implemented.

## 8. Operational checklist

Before treating a similar deployment as production-ready, validate at least:

- [ ] HTTPS listener, certificate, and HTTP-to-HTTPS redirect.
- [ ] Application health checks and failure behavior.
- [ ] EC2 replacement test and successful instance bootstrap.
- [ ] Persistent shared storage for WordPress uploads.
- [ ] Database backups, restore test, and maintenance configuration.
- [ ] Monitoring and alert delivery from an independent monitoring service.
- [ ] Least-privilege IAM and reviewed security-group rules.
- [ ] Backup and recovery procedures documented and tested.
