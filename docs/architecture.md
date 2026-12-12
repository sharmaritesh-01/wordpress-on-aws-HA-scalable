# Architecture and Traffic Flow

## Overview

The project deploys WordPress on Amazon EC2 behind an internet-facing Application Load Balancer. The application tier connects to Amazon RDS for MySQL in the VPC. An Auto Scaling group provides a mechanism to adjust the EC2 capacity, while AWS Systems Manager Session Manager provides administrative access without requiring public SSH access to the managed instances.

The infrastructure was built in the AWS Mumbai Region (`ap-south-1`) using a VPC with CIDR `10.0.0.0/16`, public and private subnets, and subnet placement across two Availability Zones.

## Architecture diagram

The editable architecture diagram is maintained as a native diagrams.net / draw.io file:

- [Open or download the draw.io diagram](aws-wordpress-architecture.drawio)

To edit it, open [diagrams.net](https://app.diagrams.net/), choose **File → Open From → Device**, and select the downloaded `.drawio` file.

The diagram distinguishes the public ALB subnets, private application tier, private database tier, and Systems Manager management path. It also shows the original EC2 host separately from the Auto Scaling-launched EC2 instance. The two healthy targets were observed during validation; the ASG configuration itself was Min 1 / Desired 1 / Max 2. The diagram does not imply that the original EC2 instance is managed by the Auto Scaling group.

## Request flow

1. A visitor sends an HTTP request to the public ALB endpoint.
2. The ALB forwards eligible requests to registered EC2 targets in its target group.
3. The target group's health check uses the application root path (`/`) to determine target health.
4. WordPress executes on EC2 using Apache and PHP.
5. WordPress connects to the RDS MySQL database over TCP port 3306. The database security group permits the application tier rather than opening MySQL broadly to the internet.
6. The Auto Scaling group maintains the configured capacity range and uses its launch template when it launches an instance.

## Administration flow

Administrators connect through AWS Systems Manager Session Manager. The EC2 instance profile includes `AmazonSSMManagedInstanceCore`; Systems Manager interface VPC endpoints provide private connectivity to the service where configured. This avoids depending on an inbound public SSH rule for routine instance administration.

## Important implementation distinction

The original WordPress EC2 instance also hosted Prometheus, Grafana, and Node Exporter. Monitoring was therefore not deployed as an independent, highly available monitoring tier. The project also did not complete shared WordPress media storage. These constraints are documented in [limitations and next steps](limitations-and-next-steps.md).
