# Architecture and Request Flow

## Overview

The project hosts WordPress on Amazon EC2 behind an internet-facing Application Load Balancer. The application tier uses Amazon RDS for MySQL as its database. An EC2 Launch Template and Auto Scaling Group provide a controlled way to launch and manage application capacity.

The infrastructure was created in the AWS Mumbai Region (`ap-south-1`) in a custom VPC with CIDR `10.0.0.0/16`. Public and private subnet tiers were planned across two Availability Zones to separate internet-facing components from application and database resources.

## Architecture diagram

![AWS WordPress architecture](../screenshots/aws%20architecture%20diagram.png)

The diagram shows the public ALB entry point, application EC2 instances, RDS MySQL, and the Systems Manager administration path. It distinguishes the original WordPress EC2 instance from the EC2 instance launched through the Auto Scaling Group.

**Important:** The original EC2 instance was not a member of the Auto Scaling Group. During validation, both it and the Auto Scaling-launched instance appeared as healthy targets in the ALB target group.

## Network and application layers

| Component | Responsibility |
|---|---|
| VPC | Provides an isolated network for the project resources. |
| Public subnets | Host the internet-facing ALB and provide the public ingress path. |
| Private subnets | Provide network placement for application and database resources, according to the configured subnet and routing design. |
| Application Load Balancer | Receives client HTTP requests and forwards them to healthy registered targets. |
| Target group | Registers EC2 application targets and evaluates their health using the configured `/` path. |
| EC2 | Runs Ubuntu, Apache, PHP and WordPress. |
| Launch Template | Defines the EC2 configuration used for Auto Scaling launches. |
| Auto Scaling Group | Maintains the configured capacity range: minimum 1, desired 1 and maximum 2. |
| Amazon RDS for MySQL | Provides the managed relational database used by WordPress. |
| Systems Manager | Provides administrative access through Session Manager without relying on inbound public SSH for routine access. |

## Website request flow

1. A browser sends an HTTP request to the public ALB endpoint.
2. The ALB listener on TCP port 80 forwards the request to the WordPress target group.
3. The target group checks application health using the root path (`/`).
4. A healthy EC2 target receives the request.
5. Apache and PHP process the WordPress request.
6. WordPress connects to Amazon RDS for MySQL over TCP port 3306.
7. The RDS security group permits database traffic from the application EC2 security group; MySQL is not intended to be exposed directly to public internet sources.

## Auto Scaling flow

The Auto Scaling Group uses the configured Launch Template when it needs to launch an instance. Its recorded capacity settings are:

| Setting | Value |
|---|---:|
| Minimum capacity | 1 |
| Desired capacity | 1 |
| Maximum capacity | 2 |

The ALB target group showed two healthy targets—the original EC2 instance and the Auto Scaling-launched instance—during the recorded validation. This confirms that both targets were registered and healthy at that point. It does not, by itself, confirm an instance replacement or recovery exercise.

## Database design

WordPress uses **Amazon RDS for MySQL** as its database backend. The database is a managed AWS service and is separate from the EC2 application hosts. The application connects to the RDS endpoint on TCP 3306 using database credentials configured on the application side.

The repository intentionally does not publish the RDS endpoint, database name, username, password, or other account-specific values. The exact RDS deployment mode and a completed Multi-AZ failover test are not confirmed in the available implementation record.

## Secure administration flow

Administrators use AWS Systems Manager Session Manager to open a shell on managed EC2 instances. The EC2 instance profile includes `AmazonSSMManagedInstanceCore`, and Systems Manager interface VPC endpoints were configured for private service connectivity.

This provides an administration path that does not require routine inbound SSH access to the instances.

## Monitoring placement

Prometheus, Grafana and Node Exporter were installed on the original WordPress EC2 instance. This provided host-level metrics and dashboards, but the monitoring services shared the lifecycle of that host. Monitoring was not deployed as a separate highly available tier.

See [Security and monitoring](security-and-monitoring.md) and [Known limitations](limitations-and-next-steps.md) for the operational details.
