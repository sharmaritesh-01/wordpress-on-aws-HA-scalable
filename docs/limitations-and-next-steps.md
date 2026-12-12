# Known Limitations and Next Steps

This project demonstrates core AWS infrastructure patterns, but several items remain before it should be considered a production-ready highly available WordPress platform.

## Known limitations

### 1. WordPress media is not shared

A shared file system such as Amazon EFS was not implemented. WordPress uploads and media stored on one EC2 instance may not be available on another instance. This can cause inconsistent content when requests are served by different targets.

**Next step:** Configure shared storage for WordPress content that must be common across instances, and validate ownership, permissions, mount behavior, and recovery.

### 2. Monitoring is coupled to the original EC2 instance

Prometheus, Grafana, and Node Exporter were installed on the original WordPress EC2 instance. If that instance becomes unavailable or is terminated, the monitoring stack may also become unavailable.

**Next step:** Move monitoring to a dedicated host or managed monitoring service, and ensure dashboards, data retention, and alert delivery do not depend on a single application instance.

### 3. HTTPS was not configured

The recorded ALB listener used HTTP on port 80. TLS termination and an HTTP-to-HTTPS redirect were not completed.

**Next step:** Provision an ACM certificate, configure an HTTPS listener on port 443, and redirect HTTP traffic to HTTPS. Confirm secure WordPress URL and cookie settings.

### 4. Auto Scaling recovery was not fully validated

The group was configured with minimum 1, desired 1, and maximum 2 instances. Both the original and Auto Scaling instances were observed as healthy in the ALB target group. However, a controlled termination and replacement test was not confirmed.

**Next step:** In a non-production environment, terminate an Auto Scaling-managed instance and verify that a replacement launches, bootstraps successfully, registers with the target group, and serves the application.

### 5. Database and application recovery need further validation

The project used Amazon RDS for MySQL, but a documented restore exercise and application recovery test were not confirmed.

**Next step:** Define backup retention, verify automated backups and snapshots, perform a restore test, and document recovery steps.

### 6. Multi-AZ resilience should be verified

The VPC design includes public and private subnets across two Availability Zones. This alone does not prove that every deployed resource or dependency is distributed and resilient across both zones.

**Next step:** Review subnet mappings, ALB enabled zones, Auto Scaling subnet configuration, RDS deployment mode, and failure behavior. Test the expected service behavior during an Availability Zone disruption where practical.

## Suggested improvement roadmap

| Priority | Improvement | Expected outcome |
|---|---|---|
| High | HTTPS with ACM and ALB listener 443 | Encrypted client connections |
| High | Shared WordPress uploads storage | Consistent content across EC2 targets |
| High | Auto Scaling replacement test | Verified instance recovery |
| High | RDS backup and restore exercise | Tested database recovery |
| Medium | Independent monitoring tier | Monitoring survives application-host failure |
| Medium | Centralized logs and alerting | Better operational visibility |
| Medium | Review IAM and security groups | Reduced access exposure |
| Medium | Document deployment automation | Repeatable infrastructure provisioning |

## Project assessment

The implementation is best described as a **scalable WordPress infrastructure prototype on AWS using ALB, EC2 Auto Scaling, and RDS**, with Session Manager-based administration and a host monitoring stack.

It demonstrates the building blocks and integration of a multi-tier AWS deployment. The limitations above should remain visible in the portfolio documentation so that the implementation's actual scope is clear.
