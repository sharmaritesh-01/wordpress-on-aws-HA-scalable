# Architecture and Traffic Flow

## Overview

The project deploys WordPress on Amazon EC2 behind an internet-facing Application Load Balancer. The application tier connects to Amazon RDS for MySQL in the VPC. An Auto Scaling group provides a mechanism to adjust the EC2 capacity, while AWS Systems Manager Session Manager provides administrative access without requiring public SSH access to the managed instances.

The infrastructure was built in the AWS Mumbai Region (`ap-south-1`) using a VPC with CIDR `10.0.0.0/16`, public and private subnets, and subnet placement across two Availability Zones.

## Architecture diagram

The following Mermaid diagram was authored for this repository from the project's implementation notes. It is a logical view; it does not imply that every component was deployed redundantly in both Availability Zones.

```mermaid
flowchart TB
    user["Website visitor"]
    admin["Administrator"]
    internet((Internet))

    subgraph aws["AWS Region: ap-south-1"]
      subgraph vpc["VPC: 10.0.0.0/16"]
        subgraph public["Public subnet tier"]
          alb["Application Load Balancer\nHTTP :80"]
        end

        subgraph private["Private application / data subnet tier"]
          tg["ALB Target Group\nHealth check: /"]
          ec2a["Original EC2\nWordPress + Apache/PHP"]
          asg["Auto Scaling Group\nMin 1 · Desired 1 · Max 2"]
          ec2b["Auto Scaling EC2\nWordPress"]
          rds["Amazon RDS\nMySQL"]
        end

        subgraph management["Private management connectivity"]
          endpoints["Systems Manager\nInterface VPC Endpoints"]
        end
      end

      iam["EC2 IAM Instance Profile\nAmazonSSMManagedInstanceCore"]
      monitor["Prometheus + Grafana\nNode Exporter on original EC2"]
      ssm["AWS Systems Manager\nSession Manager"]
    end

    user --> internet --> alb
    alb --> tg
    tg --> ec2a
    tg --> ec2b
    asg -. manages capacity .-> ec2b
    ec2a -->|"TCP 3306"| rds
    ec2b -->|"TCP 3306"| rds
    admin --> ssm --> endpoints
    endpoints --> ec2a
    endpoints --> ec2b
    iam -. attached to .-> ec2a
    iam -. attached to .-> ec2b
    ec2a --- monitor
```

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
