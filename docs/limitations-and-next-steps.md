# Known Limitations and Next Steps

This project demonstrates an AWS WordPress deployment using an Application Load Balancer, EC2 Auto Scaling and Amazon RDS for MySQL. It includes important high-availability design components, but the available implementation evidence does not establish that every application and data dependency is fully fault tolerant.

The limitations below are documented deliberately so that the project is presented accurately.

## 1. WordPress media is not shared between instances

A shared file system such as Amazon EFS was not confirmed as implemented. WordPress uploads and media stored on one EC2 instance may therefore be unavailable when a request is served by another instance.

**Next step:** Configure shared storage for WordPress content that must be available to every application instance. Validate mount behavior, file ownership, permissions and recovery.

## 2. Auto Scaling recovery test is not confirmed

The Auto Scaling Group was configured with minimum 1, desired 1 and maximum 2 instances. During validation, both the original EC2 instance and an Auto Scaling-launched instance were healthy in the ALB target group. The original instance was not part of the Auto Scaling Group.

A controlled termination and replacement test was not confirmed.

**Next step:** In a test environment, terminate an Auto Scaling-managed instance and verify that the group launches a replacement, the instance completes its bootstrap process, registers with the ALB target group and serves WordPress.

## 3. RDS Multi-AZ and database recovery require verification

The project uses Amazon RDS for MySQL. The available record does not confirm the exact RDS deployment mode, a Multi-AZ failover test, or a successful restore exercise.

**Next step:** Review the RDS deployment configuration, automated backup retention and snapshots. Perform a database restore test and, if Multi-AZ is enabled, validate the expected failover behavior.

## 4. HTTPS was not confirmed

The recorded ALB listener used HTTP on port 80. TLS termination and an HTTP-to-HTTPS redirect were not confirmed as implemented.

**Next step:** Provision an AWS Certificate Manager certificate, configure an HTTPS listener on port 443, redirect HTTP traffic to HTTPS, and verify the WordPress site and cookie settings.

## 5. Monitoring depends on the original EC2 host

Prometheus, Grafana and Node Exporter were installed on the original WordPress EC2 instance. If that instance becomes unavailable, the monitoring stack may also become unavailable.

**Next step:** Move monitoring to a dedicated host or managed monitoring service. Keep dashboards, metric retention and alert delivery independent of the application instances.

## 6. Multi-AZ design does not automatically guarantee end-to-end availability

The VPC design includes public and private subnet tiers across two Availability Zones. This alone does not prove that every resource, application dependency or data component is distributed across both zones or can recover from a zone-level disruption.

**Next step:** Verify ALB subnet mappings, Auto Scaling subnet configuration, EC2 target placement and RDS deployment mode. Test expected service behavior during a controlled failure scenario where practical.

## Improvement roadmap

| Priority | Improvement | Expected outcome |
|---|---|---|
| High | Validate Auto Scaling replacement | Demonstrated EC2 recovery |
| High | Configure shared WordPress media storage | Consistent uploads across application instances |
| High | Verify RDS backups and perform restore test | Tested database recovery |
| High | Confirm RDS Multi-AZ configuration where required | Improved database availability |
| High | Configure HTTPS with ACM | Encrypted client connections |
| Medium | Move monitoring to an independent tier | Monitoring survives application-host failure |
| Medium | Add centralized logs and alerting | Better operational visibility |
| Medium | Review IAM and security groups | Reduced access exposure |
| Medium | Document repeatable provisioning | Easier environment recreation |

## Project assessment

The implementation is best described as a **scalable WordPress infrastructure on AWS using ALB, EC2 Auto Scaling and Amazon RDS for MySQL**, with a multi-AZ network design, Session Manager-based administration and Prometheus/Grafana host monitoring.

It demonstrates the integration of AWS networking, load balancing, compute scaling, managed database services, secure administration and monitoring. The limitations above should remain visible until the corresponding improvements and tests are completed.
