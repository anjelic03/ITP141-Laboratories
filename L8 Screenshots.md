# ITP 141 — Laboratory Exercise 8 Screenshot Documentation

**Lab 8:** Prometheus and Grafana Monitoring, Snapshot DR Testing, and Network Documentation
**Platforms:** Ubuntu Server 24.04 LTS + Windows Server 2022 + VirtualBox + Draw.io
**Purpose:** Store and label screenshots for the major Lab 8 procedures, including monitoring services, Grafana dashboards, alert rules, delivered alerts, snapshot disaster-recovery testing, DR documentation, and the network diagram.

---

# STEP 1 — Member 1: Install Node Exporter

## 1.1 Download and Install Node Exporter

The worksheet specifically requires **Node Exporter 1.9.x**. Use `1.9.1`.

Create the least-privilege service account:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin node_exporter
```

Move to a temporary download directory:

```bash
cd /tmp
```

Download Node Exporter:

```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.9.1/node_exporter-1.9.1.linux-amd64.tar.gz
```

Extract it:

```bash
tar -xvf node_exporter-1.9.1.linux-amd64.tar.gz
```

Copy the binary to `/usr/local/bin/`:

```bash
sudo cp node_exporter-1.9.1.linux-amd64/node_exporter /usr/local/bin/
```

Verify the installed version:

```bash
/usr/local/bin/node_exporter --version
```

Create the systemd unit:

```bash
sudo nano /etc/systemd/system/node_exporter.service
```

Paste:

```ini
[Unit]
Description=Prometheus Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```

Save the file, then reload systemd and start Node Exporter:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
sudo systemctl status node_exporter
```

**Screenshot 01 — Node Exporter service account and active service**

![1792862386996](image/L8/1792862386996.png)

**What must be visible:**

- `node_exporter` service
- `active (running)`
- Service running under the intended Node Exporter setup
- Terminal prompt/context

---

## 1.2 Verify Node Exporter Metrics

Run:

```bash
curl http://localhost:9100/metrics | head -5
```

**Screenshot 02 — Node Exporter metrics available on port `9100`**

![1792862667145](image/L8/1792862667145.png)

**What must be visible:**

- The exact `curl` command
- Metric output returned successfully
- `localhost:9100`

> Port `9100` should remain closed to remote inbound traffic. Prometheus will scrape Node Exporter over localhost.

---

# STEP 2 — Member 1: Install and Configure Prometheus

## 2.1 Download and Install Prometheus

The worksheet requires the current **Prometheus 3.x** release. At the time this guide was updated, Prometheus `3.15.1` is the current stable 3.x release.

Create the service account:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin prometheus
```

Create the required directories:

```bash
sudo mkdir -p /etc/prometheus
sudo mkdir -p /var/lib/prometheus
```

Move to `/tmp` and download Prometheus:

```bash
cd /tmp
wget https://github.com/prometheus/prometheus/releases/download/v3.15.1/prometheus-3.15.1.linux-amd64.tar.gz
```

Extract it:

```bash
tar -xvf prometheus-3.15.1.linux-amd64.tar.gz
cd prometheus-3.15.1.linux-amd64
```

Copy the binaries:

```bash
sudo cp prometheus promtool /usr/local/bin/
```

Copy the console files and default configuration:

```bash
sudo cp -r consoles /etc/prometheus/
sudo cp prometheus.yml /etc/prometheus/prometheus.yml
```

Set ownership:

```bash
sudo chown -R prometheus:prometheus /etc/prometheus
sudo chown -R prometheus:prometheus /var/lib/prometheus
sudo chown prometheus:prometheus /usr/local/bin/prometheus
sudo chown prometheus:prometheus /usr/local/bin/promtool
```

Verify the version:

```bash
prometheus --version
```

Create the Prometheus systemd unit:

```bash
sudo nano /etc/systemd/system/prometheus.service
```

Paste:

```ini
[Unit]
Description=Prometheus Monitoring
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus \
  --web.enable-lifecycle

[Install]
WantedBy=multi-user.target
```

Do not start Prometheus yet if you still need to replace `prometheus.yml` in the next section. After the configuration is ready, run:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now prometheus
```

---

## 2.2 Configure `prometheus.yml`

The configuration must include:

- Global scrape interval: `15s`
- A `rule_files` entry
- Prometheus target: `localhost:9090`
- Node Exporter target: `localhost:9100`

Example structure:

```yaml
global:
  scrape_interval: 15s

rule_files:
  - /etc/prometheus/lab8_rules.yml

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets:
          - localhost:9090

  - job_name: node
    static_configs:
      - targets:
          - localhost:9100
```

**Screenshot 03 — Prometheus configuration**

 ![1792978819085](image/L8/1792978819085.png)

**What must be visible:**

- `scrape_interval: 15s`
- `rule_files`
- `localhost:9090`
- `localhost:9100`
- Both job names

---

## 2.3 Enable and Verify Prometheus

Enable and start the service:

```bash
sudo systemctl enable --now prometheus
sudo systemctl status prometheus
```

**Screenshot 04 — Prometheus active/running**

![1792979103270](image/L8/1792979103270.png)

**What must be visible:**

- `prometheus.service`
- `active (running)`

Open:

```text
http://localhost:9090/targets
or
curl http://localhost:9090/api/v1/targets
```

**Screenshot 05 — Both Prometheus scrape targets are UP**

![1792980479113](image/L8/1792980479113.png)

**What must be visible:**

- `prometheus` job
- `node` job
- `localhost:9090`
- `localhost:9100`
- **UP** state for both targets

---

# STEP 3 — Member 2: Install Grafana and Add Prometheus

## 3.1 Download / Install Grafana from the Official APT Repository

The worksheet specifies **Grafana 12.x**. Use a supported Grafana 12 release rather than silently upgrading to a newer major version.

Install the repository prerequisites:

```bash
sudo apt update
sudo apt install -y apt-transport-https wget gnupg
```

Create the keyring directory and download Grafana's signing key:

```bash
sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/grafana.asc https://apt.grafana.com/gpg-full.key
sudo chmod 644 /etc/apt/keyrings/grafana.asc
```

Add the stable Grafana repository:

```bash
echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
```

Update APT:

```bash
sudo apt update
```

List the available Grafana versions:

```bash
apt-cache madison grafana
```

Install the newest available **12.x** package shown in the list. For example, if `12.4.12` is available:

```bash
sudo apt install grafana=12.4.12 -y
```

If APT shows a longer version string with a package revision, copy that exact version string instead.

Enable and start Grafana:

```bash
sudo systemctl enable --now grafana-server
sudo systemctl status grafana-server
```

Verify the installed version:

```bash
grafana server -v
```

**Screenshot 06 — Grafana server active/running**

![1792998956561](image/L8/1792998956561.png)

**What must be visible:**

- `grafana-server.service`
- `active (running)`

---

## 3.2 Open the Required UFW Ports

Laboratory Exercise 6 configured UFW with default-deny inbound, so allow Grafana and Prometheus only from the lab subnet:

```bash
sudo ufw allow from 192.168.10.0/24 to any port 3000 proto tcp comment 'Grafana'
sudo ufw allow from 192.168.10.0/24 to any port 9090 proto tcp comment 'Prometheus'
sudo ufw status numbered
```

Do **not** expose Node Exporter port `9100`.

**Screenshot 07 — UFW rules for Grafana and Prometheus**

![1792999169543](image/L8/1792999169543.png)

**What must be visible:**

- Port `3000/tcp` allowed from `192.168.10.0/24`
- Port `9090/tcp` allowed from `192.168.10.0/24`
- No corresponding inbound rule exposing `9100`

---

## 3.3 Connect to Grafana from Windows Server

From the Windows Server guest, browse to:

```text
http://192.168.10.12:3000
```

Sign in as the Grafana administrator and change the default password when prompted.

Add a Prometheus data source using:

```text
http://localhost:9090
```

Use Grafana's data-source test.

**Screenshot 08 — Prometheus data source successfully connected**

![1793108559429](image/L8/1793108559429.png)

**What must be visible:**

- Prometheus data source
- URL `http://localhost:9090`
- Successful connection/test result

---

# STEP 4 — Member 2: Build the Five-Panel Grafana Dashboard

Create a dashboard named:

```text
DOrSU_SAM_Lab8
```

## 4.1 CPU Usage

Use:

```promql
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

**Screenshot 09 — CPU Usage panel**

![1793110938844](image/L8/1793110938844.png)

**What must be visible:**

- Panel title
- PromQL query
- Current graph/value

---

## 4.2 Memory Usage

Use:

```promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
```

Use `MemAvailable`, not `MemFree`.

**Screenshot 10 — Memory Usage panel**

![1793110924167](image/L8/1793110924167.png)

**What must be visible:**

- Panel title
- Query using `MemAvailable`
- Current graph/value

---

## 4.3 Disk Usage

Use:

```promql
100 * (
  node_filesystem_size_bytes{mountpoint="/",fstype!="tmpfs"}
  - node_filesystem_free_bytes{mountpoint="/",fstype!="tmpfs"}
)
/
node_filesystem_size_bytes{mountpoint="/",fstype!="tmpfs"}
```

**Screenshot 11 — Disk Usage panel**

![1793111764297](image/L8/1793111764297.png)

**What must be visible:**

- `mountpoint="/"`
- `fstype!="tmpfs"`
- Disk percentage visualization

---

## 4.4 System Uptime

Use:

```promql
node_time_seconds - node_boot_time_seconds
```

**Screenshot 12 — System Uptime panel**

![1793111777718](image/L8/1793111777718.png)

---

## 4.5 Network RX

Use:

```promql
rate(node_network_receive_bytes_total{device!="lo"}[1m])
```

**Screenshot 13 — Network RX panel**

![1793111806290](image/L8/1793111806290.png)

**What must be visible:**

- Query excludes loopback with `device!="lo"`
- Network receive activity

---

## 4.6 Capture the Full Dashboard

Arrange all five panels so the complete dashboard can be seen together.

**Screenshot 14 — Full `DOrSU_SAM_Lab8` dashboard**

![1793111815115](image/L8/1793111815115.png)

**What must be visible:**

- Dashboard name `DOrSU_SAM_Lab8`
- CPU Usage
- Memory Usage
- Disk Usage
- System Uptime
- Network RX

---

# STEP 5 — Member 3: Configure Prometheus Alert Rules

## 5.1 Create `lab8_rules.yml`

Create:

```text
/etc/prometheus/lab8_rules.yml
```

The worksheet requires group name `lab8` and two alert rules.

```yaml
groups:
  - name: lab8
    rules:
      - alert: CPUHigh
        expr: 100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "CPU usage is above 80%"

      - alert: DiskHigh
        expr: 100 - (node_filesystem_free_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"} * 100) > 85
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Root filesystem disk usage is above 85%"
```

> Use straight ASCII quotation marks. `severity` belongs under `labels:`.

**Screenshot 15 — Prometheus alert-rules YAML**

![1793184212441](image/L8/1793184212441.png)

**What must be visible:**

- Group name `lab8`
- `CPUHigh`
- `DiskHigh`
- `for:` values
- `severity` labels
- Human-readable annotations

---

## 5.2 Reload and Verify the Rules

If Prometheus was started with `--web.enable-lifecycle`, reload using:

```bash
curl -X POST http://localhost:9090/-/reload
```

Otherwise restart Prometheus:

```bash
sudo systemctl restart prometheus
```

Then open:

```text
http://192.168.10.12:9090/rules
```

**Screenshot 16 — Prometheus rules loaded without errors**

![1793184313981](image/L8/1793184313981.png)

**What must be visible:**

- `CPUHigh`
- `DiskHigh`
- Rules loaded successfully
- No rule parsing error

> In production, longer `for` periods such as the module's 5-minute and 10-minute examples reduce false positives. The shorter Lab 8 periods are used so the rules can fire during the laboratory session.

---

# STEP 6 — Member 3: Configure Grafana Alert Delivery

## 6.1 Create the Contact Point

In Grafana open:

```text
Alerting
→ Contact points
→ New contact point
```

Name it:

```text
Lab8_Alert
```

If SMTP is not configured, the worksheet allows a webhook listener such as:

```bash
nc -lk 9999
```

with the webhook pointed to:

```text
http://localhost:9999
```

Use **Test** on the contact point first.

**Screenshot 17 — `Lab8_Alert` contact point**

![1793185916912](image/L8/1793185916912.png)

**What must be visible:**

- Contact point name `Lab8_Alert`
- Notification method
- Test attempt/result

---

## 6.2 Create the Grafana CPU Alert Rule

Open:

```text
Alerting
→ Alert rules
→ New alert rule
```

Configure:

- CPU expression
- Threshold above `80`
- Pending period `1m`
- Route to `Lab8_Alert`

**Screenshot 18 — Grafana CPU alert rule**

![1793194207350](image/L8/1793194207350.png)

**What must be visible:**

- CPU expression
- Threshold `> 80`
- Pending period `1m`
- Contact point/routing to `Lab8_Alert`

---

## 6.3 Deliberately Fire the CPU Alert (Watch the video)

A single busy process may only saturate one CPU core. Start one process per core:

```bash
for i in $(seq $(nproc)); do yes > /dev/null & done
```

Wait for the CPU rule to satisfy its pending period and fire.

Stop the test load afterward:

```bash
pkill yes
```

**Screenshot 19 — Fired alert delivered to the notification channel**

![1793193924849](image/L8/1793193924849.png)

![1793193955894](image/L8/1793193955894.png)

**What must be visible:**

- Alert in firing state
- Delivered notification/message
- Evidence that the configured channel actually received the alert

---

# STEP 7 — Member 4: Perform the Snapshot Disaster-Recovery Test

## 7.1 Prepare the nginx Service Page

Install nginx if it is not already present, then create the Lab 8 page:

```bash
echo "DOrSU Lab 8 service page" | sudo tee /var/www/html/index.html
curl http://localhost
```

**Screenshot 20 — nginx service page working before the DR test**

![1793194524007](image/L8/1793194524007.png)

**What must be visible:**

- `curl http://localhost`
- `DOrSU Lab 8 service page`

---

## 7.2 Take the `Pre-DR-Test` Snapshot

Take the snapshot **only after the monitoring stack is working**.

In VirtualBox:

```text
Machine
→ Take Snapshot
→ Name: Pre-DR-Test
```

Record the snapshot time for the RPO comparison.

**Screenshot 21 — `Pre-DR-Test` snapshot**

![1793194662157](image/L8/1793194662157.png)

**What must be visible:**

- Ubuntu VM name
- Snapshot name `Pre-DR-Test`
- Snapshot tree
- Snapshot timestamp if available

---

## 7.3 Simulate the Failure

Record the failure start time, then run:

```bash
sudo systemctl stop nginx
sudo rm -f /var/www/html/index.html
```

Record the time when the failure is first detected.

**Screenshot 22 — Simulated nginx failure**

![1793194761776](image/L8/1793194761776.png)

**What must be visible:**

- `systemctl stop nginx`
- Removal of `/var/www/html/index.html`
- Evidence that nginx/service page is unavailable
- Recorded time or terminal timestamp where practical

### Detection question

The CPU and disk rules do **not** directly detect a stopped nginx web service.

A suitable additional rule would monitor nginx/service availability, for example a scrape/availability check whose result becomes unavailable when the target stops responding.

---

## 7.4 Restore the Snapshot

Power off the Ubuntu guest before restoring the VirtualBox snapshot.

Restore:

```text
Pre-DR-Test
```

Then start the VM.

**Screenshot 23 — `Pre-DR-Test` snapshot restored**

![1793194884071](image/L8/1793194884071.png)

**What must be visible:**

- VM powered off during restore
- `Pre-DR-Test`
- Restored/current snapshot state

---

## 7.5 Verify Recovery

Run:

```bash
sudo systemctl status nginx
curl http://localhost
```

Record the restore completion time.

**Screenshot 24 — nginx successfully restored**

![1793194978782](image/L8/1793194978782.png)

**What must be visible:**

- nginx `active (running)`
- Successful `curl http://localhost`
- `DOrSU Lab 8 service page`

---
