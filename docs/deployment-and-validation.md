# Deployment and Validation

This document summarizes the main implementation stages and the checks recorded during the project. It is intended as a clear project runbook, not as a copy of account-specific settings or secrets.

## 1. Create the network foundation

- Selected the AWS Mumbai Region: `ap-south-1`.
- Created a custom VPC with CIDR `10.0.0.0/16`.
- Designed public and private subnet tiers across two Availability Zones.
- Used route tables and security groups to control communication between the load balancer, application instances and database.

**Traffic design:** Public web traffic enters through the ALB. The application and database tiers are not intended to receive unrestricted direct internet traffic.

## 2. Provision Amazon RDS for MySQL

- Created an Amazon RDS for MySQL database for WordPress.
- Configured the application to connect to the RDS database endpoint.
- Allowed inbound MySQL traffic on TCP port 3306 from the WordPress application EC2 security group.
- Kept database credentials and endpoint information out of source control.

RDS is the WordPress database backend; MySQL is not documented as a database installed locally on the WordPress EC2 instance. The available implementation record does not confirm the RDS Multi-AZ deployment setting or a completed failover test.

## 3. Prepare the WordPress application tier

- Prepared Ubuntu EC2 instances with Apache, PHP and WordPress.
- Configured WordPress to use Amazon RDS for MySQL.
- Created an EC2 Launch Template for instances launched by Auto Scaling.
- Configured the Auto Scaling Group with the following capacity values:

| Auto Scaling setting | Value |
|---|---:|
| Minimum | 1 |
| Desired | 1 |
| Maximum | 2 |

The original WordPress EC2 instance and an instance launched by the Auto Scaling Group were both observed as healthy in the ALB target group during validation. The original instance was not part of the Auto Scaling Group.

## 4. Configure the Application Load Balancer

- Created an internet-facing Application Load Balancer.
- Configured an HTTP listener on TCP port 80.
- Forwarded incoming requests to the WordPress target group.
- Set the target-group health-check path to `/`.

The recorded implementation used HTTP. HTTPS termination and an HTTP-to-HTTPS redirect were not confirmed as configured.

## 5. Configure secure instance administration

- Attached an EC2 IAM instance profile with `AmazonSSMManagedInstanceCore`.
- Configured Systems Manager interface VPC endpoints for private service connectivity.
- Used AWS Systems Manager Session Manager for administrative shell access.

The instance role also included `CloudWatchAgentServerPolicy`. An attached IAM policy alone does not prove that the CloudWatch Agent was installed, configured or successfully publishing telemetry.

## 6. Configure infrastructure monitoring

Prometheus, Grafana and the Ubuntu `prometheus-node-exporter` package were installed on the original WordPress EC2 instance.

- **Node Exporter** exposed host-level metrics on TCP port 9100.
- **Prometheus** scraped `localhost:9100` using the `wordpress-server` job and provided its web interface on port 9090.
- **Grafana** used Prometheus as a data source and provided dashboards on port 3000.
- The Node Exporter Full dashboard (Grafana dashboard ID 1860) was used for host monitoring.

The complete package installation, Grafana APT repository setup, Prometheus scrape configuration and verification commands are documented in [Security and monitoring](security-and-monitoring.md#monitoring-installation-and-configuration). The screenshots provide visual evidence of the Prometheus graph and Grafana dashboard.

Since the monitoring stack ran on the original application host, it was not independent of that instance.

## 7. Validation results

| Validation | Recorded result |
|---|---|
| WordPress home page | `/` returned HTTP 200 |
| WordPress login page | `/wp-login.php` returned HTTP 200 |
| ALB target health | Original EC2 and Auto Scaling EC2 were both healthy when checked |
| Session Manager | Used for administrative shell access |
| Host monitoring | Prometheus, Grafana and Node Exporter configured on the original EC2 instance |

These results describe the state observed during testing. They do not guarantee that the resources remain active or that failure recovery has been fully validated.

## 8. Tests not confirmed

The following items should not be represented as completed tests:

- Terminating an Auto Scaling-managed EC2 instance and verifying successful replacement.
- Confirming that a replacement instance completes application bootstrap and serves WordPress.
- Validating consistent WordPress uploads and media across multiple EC2 instances.
- Configuring and testing HTTPS/TLS on the ALB.
- Performing an RDS restore or Multi-AZ failover exercise.
- Demonstrating independent monitoring availability during an application-host outage.

## 9. Operational validation checklist

Before using a similar design for production workloads, validate:

- [ ] HTTPS listener on port 443 with an ACM certificate and HTTP-to-HTTPS redirect.
- [ ] ALB health checks and application failure behavior.
- [ ] Auto Scaling replacement, bootstrap and target registration.
- [ ] Shared persistent storage for WordPress uploads and media.
- [ ] RDS backup retention and a successful database restore test.
- [ ] RDS deployment mode and Multi-AZ behavior, where required.
- [ ] Monitoring and alert delivery independent of application instances.
- [ ] Least-privilege IAM roles and reviewed security-group rules.
- [ ] Documented backup, recovery and cleanup procedures.
