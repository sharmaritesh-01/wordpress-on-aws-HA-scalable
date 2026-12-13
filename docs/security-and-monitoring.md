# Security and Monitoring

## Network security

The project uses a custom VPC with public and private subnet tiers. The intended traffic boundaries are:

| Source | Destination | Port / protocol | Purpose |
|---|---|---|---|
| Internet clients | Application Load Balancer | TCP 80 / HTTP | Public website access |
| ALB security group | WordPress EC2 security group | Configured application port | Forward web requests |
| WordPress EC2 security group | RDS security group | TCP 3306 | MySQL database connectivity |
| Managed EC2 instance | Systems Manager endpoints | HTTPS / TCP 443 | Session Manager and Systems Manager communication |

Use security-group references for communication between tiers wherever possible. Avoid broad inbound rules for application administration or database access. The application rule must match the listener and target-group port actually configured.

## IAM and instance administration

The EC2 instance profile included:

- `AmazonSSMManagedInstanceCore` to support Systems Manager managed-instance functionality.
- `CloudWatchAgentServerPolicy` as part of the instance role configuration.

AWS Systems Manager Session Manager was used for administrative shell access. This avoids depending on an inbound public SSH rule for routine administration.

An attached IAM policy is not evidence that an agent is installed or publishing data. CloudWatch Agent installation and telemetry delivery must be checked independently before claiming CloudWatch monitoring.

Recommended operational practices:

- Prefer IAM roles over long-lived AWS access keys on EC2 instances.
- Grant only the permissions required for each workload and administrator.
- Use Session Manager where possible instead of exposing SSH.
- Keep credentials out of source control, shell history and application logs.

## Amazon RDS for MySQL security

WordPress uses Amazon RDS for MySQL as its database backend.

- The application connects to RDS over TCP port 3306.
- The RDS security group permits MySQL traffic from the WordPress EC2 security group.
- Do not expose the database to unrestricted internet sources.
- Keep the RDS endpoint and database credentials out of public documentation.
- Store credentials in an appropriate secret-management service and restrict access to them.

The repository does not publish database passwords, usernames, endpoint values or other sensitive configuration.

## Monitoring architecture

The monitoring stack was installed on the original WordPress EC2 instance. The components had the following roles:

| Component | Role | Port |
|---|---|---:|
| Node Exporter | Exposes host-level Linux metrics | 9100 |
| Prometheus | Scrapes and stores metrics | 9090 |
| Grafana | Displays metrics in dashboards | 3000 |

Prometheus scraped Node Exporter from `localhost:9100` using the `wordpress-server` scrape job. The Node Exporter Full dashboard (Grafana dashboard ID 1860) was used to view host metrics.

### Monitoring installation and configuration

The following procedure documents the package installation and configuration used for the Ubuntu monitoring host. Run the commands on the original WordPress EC2 instance with an account that has sudo privileges.

#### 1. Update Ubuntu and install prerequisites

```bash
# Refresh package metadata and install available package updates
sudo apt update
sudo apt upgrade -y

# Install utilities required for repository and package setup
sudo apt install -y wget curl apt-transport-https software-properties-common
```

#### 2. Install Prometheus

```bash
# Install Prometheus from the Ubuntu package repository
sudo apt install -y prometheus

# Enable Prometheus at boot and start it now
sudo systemctl enable --now prometheus

# Check the Prometheus health endpoint
curl http://localhost:9090/-/healthy
```

Prometheus configuration file: `/etc/prometheus/prometheus.yml`.

#### 3. Install Node Exporter

```bash
# Install the Ubuntu Node Exporter package
sudo apt install -y prometheus-node-exporter

# Enable the service at boot and start it now
sudo systemctl enable --now prometheus-node-exporter

# Confirm that Node Exporter is returning host metrics
curl http://localhost:9100/metrics
```

The package and systemd service are named `prometheus-node-exporter`. This is different from manually creating a user or service named `node_exporter`.

#### 4. Configure Prometheus to scrape Node Exporter

Open the Prometheus configuration file:

```bash
sudo nano /etc/prometheus/prometheus.yml
```

Add the following job under the existing top-level `scrape_configs:` section. Preserve the existing global settings and any other scrape jobs.

```yaml
  - job_name: 'wordpress-server'
    static_configs:
      - targets: ['localhost:9100']
```

Check the YAML indentation, save the file, and restart Prometheus:

```bash
# Restart Prometheus so it loads the updated scrape configuration
sudo systemctl restart prometheus

# Check Prometheus service status
sudo systemctl status prometheus
```

After Prometheus restarts, open its Targets page at `http://<PROMETHEUS-HOST>:9090/targets` from an allowed network and confirm that the `wordpress-server` target is UP. Do not expose the Prometheus interface directly to the public internet.

#### 5. Add the Grafana APT repository and install Grafana

Grafana was installed from the official Grafana APT repository:

```bash
# Create the directory used for APT repository signing keys
sudo mkdir -p /etc/apt/keyrings

# Download and register the Grafana package signing key
wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null

# Add the stable Grafana APT repository
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list

# Refresh package metadata and install Grafana
sudo apt update
sudo apt install -y grafana

# Enable Grafana at boot and start it now
sudo systemctl enable --now grafana-server
```

Verify the Grafana service:

```bash
sudo systemctl status grafana-server
```

Grafana listens on TCP port 3000 by default. Access it through a restricted administrative path, not an unrestricted public security-group rule.

#### 6. Verify the monitoring services and ports

```bash
# Check all three systemd services
sudo systemctl status prometheus
sudo systemctl status prometheus-node-exporter
sudo systemctl status grafana-server

# Check whether the expected TCP ports are listening
sudo ss -tulpn | grep -E ':3000|:9090|:9100'

# Check Prometheus health and Node Exporter metrics locally
curl -fsS http://localhost:9090/-/healthy
curl -fsS http://localhost:9100/metrics | head
```

#### 7. Configure Grafana

1. Open Grafana at `http://<GRAFANA-HOST>:3000` from a permitted network.
2. Add Prometheus as a data source.
3. Set the Prometheus server URL to `http://localhost:9090` when Grafana and Prometheus are running on the same EC2 instance.
4. Save and test the data source.
5. Import the Node Exporter Full dashboard using dashboard ID `1860`.

If Grafana and Prometheus are moved to different hosts, replace `localhost` with the reachable private address of the Prometheus host and update the network rules accordingly.

### Monitoring screenshots

**Prometheus graph**

![Prometheus graph dashboard](../screenshots/Prometheus__graph_dashboard.png)

**Grafana dashboard**

![Grafana dashboard](../screenshots/Grafana_dashboard.png)

This setup provided practical infrastructure observability. It was not a highly available monitoring tier because Prometheus and Grafana shared the lifecycle of the original application instance.

## Screenshot and endpoint hygiene

The committed monitoring screenshots were captured from the project environment and visibly contain a public host address and direct HTTP monitoring URLs. Treat these as historical evidence, not as recommended exposure.

Before sharing the repository publicly, replace the screenshots with sanitized versions that conceal public IP addresses, hostnames and direct service URLs. Restrict Prometheus and Grafana to trusted networks or access them through an authenticated, controlled path; do not expose their web interfaces directly to the public internet.

## Production security improvements

1. Configure TLS termination on the ALB with an AWS Certificate Manager certificate and redirect HTTP traffic to HTTPS.
2. Keep RDS private and restrict inbound MySQL access to the application security group.
3. Use Systems Manager for administration and review IAM permissions regularly.
4. Store database credentials in AWS Secrets Manager or Systems Manager Parameter Store with least-privilege access.
5. Review security-group rules and remove unused ingress and egress permissions.
6. Define backup retention, log retention and recovery objectives.
7. Move monitoring to an independent host or managed service if monitoring must remain available during application-host failure.
8. Configure and test alerts for application availability, EC2 health, database health and capacity.
