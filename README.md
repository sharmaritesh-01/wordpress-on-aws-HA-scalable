# Scalable WordPress Infrastructure on AWS

A hands-on DevOps project demonstrating how to deploy WordPress on AWS with a load-balanced EC2 compute tier, Amazon RDS for MySQL, Auto Scaling, private networking, and secure instance administration through AWS Systems Manager.

> **Project status:** Learning / portfolio implementation. The architecture includes high-availability building blocks, but it is not presented as a fully production-ready or fully fault-tolerant deployment. See [known limitations](docs/limitations-and-next-steps.md).

## Architecture overview

- **Networking:** Custom VPC (`10.0.0.0/16)) with public and private subnets across two Availability Zones in `ap-south-1` (Mumbai).
- **Ingress:** Internet-facing Application Load Balancer (ALB), HTTP listener on port 80, and a target group with a `/` health check.
- **Compute:** WordPress hosted on EC2 instances. An Auto Scaling group uses a launch template and is configured with minimum 1, desired 1, and maximum 2 instances.
- **Database:** Amazon RDS for MySQL, accessed by the WordPress compute tier on TCP 3306 through security-group rules.
- **Administration:** AWS Systems Manager Session Manager, supported by an EC2 IAM instance profile and Systems Manager interface VPC endpoints.
- **Monitoring:** Prometheus, Grafana, and Node Exporter were installed on the original WordPress EC2 instance.

See [architecture and traffic flow](docs/architecture.md) for the original Mermaid diagram.

## Technology stack

| Area | Services / tools |
|---|---|
| Cloud | AWS |
| Network | Amazon VPC, public/private subnets, security groups |
| Load balancing | Application Load Balancer, target group |
| Compute | Amazon EC2, Launch Template, Auto Scaling |
| Database | Amazon RDS for MySQL |
| Secure access | AWS Systems Manager Session Manager, IAM |
| Monitoring | Prometheus, Grafana, Node Exporter |
| Application | WordPress, Apache, PHP |

## Repository structure

```text
.
├── README.md
└── docs/
    ├── architecture.md
    ├── deployment-and-validation.md
    ├── security-and-monitoring.md
    └── limitations-and-next-steps.md
```

## Validation performed

- WordPress root path (`/`) and login path (`/wp-login.php`) returned HTTP 200 during validation.
- The ALB target group showed both the original EC2 instance and the Auto Scaling instance as healthy at the time of testing.
- Session Manager was used for administrative shell access.
- Prometheus and Grafana were configured on the original EC2 instance, with the Node Exporter Full dashboard (Grafana dashboard ID 1860) used for host metrics.

These are point-in-time project observations, not a guarantee of current resource state. The Auto Scaling replacement/failure-recovery scenario was not confirmed as a completed test.

## Documentation

- [Architecture and request flow](docs/architecture.md)
- [Deployment and validation notes](docs/deployment-and-validation.md)
- [Security and monitoring](docs/security-and-monitoring.md)
- [Limitations and future improvements](docs/limitations-and-next-steps.md)

## Security note

This repository intentionally excludes credentials, private keys, database passwords, account identifiers, live resource identifiers, and application configuration files containing secrets. Do not commit `.pem` files, access keys, database credentials, or an unredacted `wp-config.php`.

## Cleanup

Before deleting AWS resources, take any required backups and confirm whether the database, WordPress content, and monitoring data need to be retained. Remove resources in a dependency-aware order and verify that billable resources have been terminated or deleted.

---

**Purpose:** Demonstrate practical AWS infrastructure, networking, compute, database integration, secure administration, and monitoring concepts through a WordPress deployment.
