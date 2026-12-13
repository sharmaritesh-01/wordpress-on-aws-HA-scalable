# Scalable and Highly Available WordPress Infrastructure on AWS

A practical AWS DevOps project that deploys WordPress behind an **Application Load Balancer (ALB)**, uses **EC2 Auto Scaling** for application capacity, and stores application data in **Amazon RDS for MySQL**.

The implementation demonstrates a multi-tier AWS architecture, private database connectivity, secure instance administration through AWS Systems Manager, and infrastructure monitoring with Prometheus and Grafana.

> **Implementation scope:** This is a hands-on portfolio project with high-availability building blocks. The ALB, multi-AZ subnet design, Auto Scaling configuration, and managed RDS database are implemented. Some end-to-end resilience capabilities—such as shared WordPress media storage, a confirmed RDS Multi-AZ deployment, and controlled failover testing—are not claimed as completed. See [Known limitations](docs/limitations-and-next-steps.md).

## Architecture at a glance

| Layer | Implementation |
|---|---|
| AWS Region | Mumbai — `ap-south-1` |
| Network | Custom VPC (`10.0.0.0/16`), public and private subnet tiers across two Availability Zones |
| Entry point | Internet-facing Application Load Balancer, HTTP listener on port 80 |
| Application | WordPress on Ubuntu EC2 with Apache and PHP |
| Scaling | EC2 Launch Template and Auto Scaling Group — minimum 1, desired 1, maximum 2 |
| Database | Amazon RDS for MySQL, reached from the application tier over TCP 3306 |
| Administration | AWS Systems Manager Session Manager and EC2 IAM instance profile |
| Monitoring | Prometheus, Grafana and Node Exporter on the original WordPress EC2 instance |

## Architecture

The diagram below represents the deployed network and application flow. The original WordPress EC2 host and the Auto Scaling-managed instance are shown separately: the original host was not part of the Auto Scaling Group.

![AWS WordPress architecture](screenshots/aws%20architecture%20diagram.png)

### Request flow

1. A visitor accesses the public Application Load Balancer.
2. The ALB forwards the request to a healthy EC2 target in its target group.
3. Apache and PHP serve the WordPress application.
4. WordPress connects to Amazon RDS for MySQL over TCP port 3306. Database access is restricted through security-group rules rather than opened to the internet.
5. The Auto Scaling Group uses its Launch Template to launch EC2 capacity within its configured limits.

## Running WordPress application

The screenshot below records the deployed WordPress site.

![Running WordPress website](screenshots/wordpress-live-site.png)

## Monitoring evidence

Prometheus was used to collect host metrics exposed by Node Exporter, and Grafana was used to visualize them.

| Prometheus | Grafana |
|---|---|
| ![Prometheus graph](screenshots/Prometheus__graph_dashboard.png) | ![Grafana dashboard](screenshots/Grafana_dashboard.png) |

Monitoring was installed on the original WordPress EC2 instance; it was not deployed as a separate highly available monitoring tier.

## Technology stack

| Area | Services and tools |
|---|---|
| Cloud | Amazon Web Services (AWS) |
| Networking | Amazon VPC, subnets, route tables, security groups |
| Load balancing | Application Load Balancer (ALB), target group |
| Compute | Amazon EC2, Launch Template, Auto Scaling Group |
| Database | Amazon RDS for MySQL |
| Secure administration | AWS Systems Manager Session Manager, IAM |
| Monitoring | Prometheus, Grafana, Node Exporter |
| Web application | WordPress, Apache, PHP |
| Operating system | Ubuntu |

## Ubuntu EC2 setup commands

The following commands provide a reference for preparing the Ubuntu EC2 instance, installing the WordPress web-server dependencies, connecting to Amazon RDS for MySQL, and checking the monitoring services.

> **Scope:** These commands document the main Ubuntu setup procedure used for this project. They are provided as a reproducible reference; package versions and AWS resource values may differ in another environment. Replace the RDS placeholders with values from your own database configuration. The complete monitoring installation and configuration procedure is documented in [Security and monitoring](docs/security-and-monitoring.md#monitoring-installation-and-configuration).

### 1. Update Ubuntu and install Apache

```bash
# Update the Ubuntu package lists
sudo apt update -y

# Install the Apache web server
sudo apt install apache2 -y

# Enable Apache at boot and start it immediately
sudo systemctl enable --now apache2

# Check the Apache service status
sudo systemctl status apache2
```

### 2. Install PHP and required extensions

```bash
# Install PHP and extensions required by WordPress
sudo apt install php libapache2-mod-php php-mysql php-curl php-gd php-mbstring php-xml php-xmlrpc php-soap php-intl php-zip -y

# Verify the installed PHP version
php -v

# Restart Apache to apply PHP configuration
sudo systemctl restart apache2

# Enable Apache URL rewriting for WordPress permalinks
sudo a2enmod rewrite
```

### 3. Download and configure WordPress files

```bash
# Move to the temporary directory
cd /tmp

# Download the latest WordPress package
wget https://wordpress.org/latest.tar.gz

# Extract the WordPress archive
tar -xvzf latest.tar.gz

# Copy WordPress files into Apache's document root
sudo cp -r wordpress/* /var/www/html/
```

### 4. Set WordPress file ownership and permissions

```bash
# Set Apache as the owner of the WordPress files
sudo chown -R www-data:www-data /var/www/html/

# Set directory permissions to 755
sudo find /var/www/html/ -type d -exec chmod 755 {} \;

# Set file permissions to 644
sudo find /var/www/html/ -type f -exec chmod 644 {} \;
```

### 5. Connect to Amazon RDS for MySQL

```bash
# Install the MySQL command-line client
sudo apt install mysql-client -y

# Connect to the RDS MySQL database
# Replace the placeholders with your actual RDS endpoint and database username
mysql -h <RDS-ENDPOINT> -P 3306 -u <DB-USERNAME> -p
```

### 6. Verify Apache and WordPress responses

```bash
# Check the local web-server response
curl -I http://localhost

# Check the WordPress login page response
curl -I http://localhost/wp-login.php
```

### 7. Prometheus, Node Exporter and Grafana

The monitoring stack was installed on the original WordPress EC2 instance. Node Exporter exposed host metrics on TCP port 9100, Prometheus collected those metrics on port 9090, and Grafana provided dashboards on port 3000.

The Node Exporter package used on Ubuntu was `prometheus-node-exporter`; its systemd service is also named `prometheus-node-exporter`.

The complete installation, Prometheus scrape configuration, service verification commands and Grafana repository setup are documented in [Security and monitoring — Monitoring installation and configuration](docs/security-and-monitoring.md#monitoring-installation-and-configuration).

| Component | Ubuntu package / service | Default port |
|---|---|---:|
| Prometheus | `prometheus` | 9090 |
| Node Exporter | `prometheus-node-exporter` | 9100 |
| Grafana | `grafana` / `grafana-server` | 3000 |

Note: Updated ports at AWS security group - Inbound rule.

## Repository structure

```text
.
├── README.md
├── docs/
│   ├── architecture.md
│   ├── deployment-and-validation.md
│   ├── security-and-monitoring.md
│   └── limitations-and-next-steps.md
└── screenshots/
    ├── aws architecture diagram.png
    ├── wordpress-live-site.png
    ├── Prometheus__graph_dashboard.png
    └── Grafana_dashboard.png
```

## Validation recorded

The following checks were observed during project validation:

- WordPress home page (`/`) and login page (`/wp-login.php`) returned HTTP 200.
- The ALB target group showed the original EC2 instance and the Auto Scaling-launched EC2 instance as healthy at the time of inspection.
- AWS Systems Manager Session Manager was used for administrative shell access.
- Prometheus, Grafana and Node Exporter were configured on the original EC2 host.

These are point-in-time observations, not a guarantee that the AWS resources are still running. A controlled Auto Scaling replacement test and full application recovery test were not confirmed.

## Project documentation

- [Architecture and request flow](docs/architecture.md)
- [Deployment and validation](docs/deployment-and-validation.md)
- [Security and monitoring](docs/security-and-monitoring.md)
- [Known limitations and next steps](docs/limitations-and-next-steps.md)

### Screenshot hygiene

The monitoring screenshots are historical evidence from the project environment. Before keeping this repository public, replace them with sanitized copies that hide public IP addresses, hostnames, and direct monitoring service URLs. Do not expose Prometheus or Grafana directly to the internet.

## Security

Credentials and environment-specific secrets are intentionally excluded. Never commit private keys, AWS access keys, database passwords, or an unredacted `wp-config.php`. Use IAM roles and an appropriate secret-management service for operational credentials.

## Cleanup

Before removing AWS resources, confirm whether the database, WordPress files, backups, and monitoring data must be retained. Back up required data, remove dependent resources in a controlled order, and verify that billable resources have been stopped or deleted.

---

**Project focus:** AWS networking, load balancing, EC2 Auto Scaling, managed MySQL database integration, secure administration, and infrastructure observability.
