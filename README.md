# Cloud-Based Intrusion Detection System with Suricata, AWS GuardDuty, CloudWatch and Grafana

A two-layer (defense-in-depth) intrusion detection system on AWS. **Amazon GuardDuty** watches the virtual network from the outside (agentless), while **Suricata** inspects packets on the host itself. Both feed one alerting and visualization pipeline: **EventBridge → SNS → email** for cloud-native findings, and **CloudWatch Agent → CloudWatch Logs → Grafana** for host-level alerts.

![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20GuardDuty%20%7C%20SNS%20%7C%20EventBridge%20%7C%20CloudWatch-FF9900?logo=amazonaws&logoColor=white)
![Suricata](https://img.shields.io/badge/Suricata-8.0.3-EF3B2D)
![Grafana](https://img.shields.io/badge/Grafana-dashboards-F46800?logo=grafana&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04-E95420?logo=ubuntu&logoColor=white)

<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/architecture.png" alt="System architecture" width="85%"><br><em>Two detection layers feeding one monitoring pipeline</em></p>

## Table of contents
1. [Overview](#overview)
2. [Team](#team)
3. [Architecture](#architecture)
4. [Repository layout](#repository-layout)
5. [Implementation](#implementation)
6. [Red-team test and results](#red-team-test-and-results)
7. [Troubleshooting notes](#troubleshooting-notes)
8. [Security notes](#security-notes)
9. [Future work](#future-work)

## Overview

Traditional perimeter rules (static firewall ports) cannot keep up with port scanning, brute force and other reconnaissance. The shared responsibility model also leaves OS-level and traffic-level security with the cloud customer. This project answers three questions:

1. How can six AWS services (EC2, GuardDuty, SNS, EventBridge, CloudWatch, CloudTrail) be combined with third-party tools (Suricata, Grafana) into one layered IDS?
2. How can GuardDuty findings be forwarded automatically so the administrator gets a real-time email alert?
3. How reliable and accurate is the combined system against an aggressive Nmap port scan?

| Layer | Tool | Scope | Output |
|---|---|---|---|
| 1. Cloud-native | Amazon GuardDuty | VPC Flow Logs and CloudTrail, no agent on the host | Finding `Recon:EC2/Portscan`, email through SNS |
| 2. Host-based | Suricata (Deep Packet Inspection) | Packets on interface `ens5` | `fast.log`, shipped to CloudWatch, shown in Grafana |

**Scope and constraints**
- Everything runs in one AWS Academy student account, region `us-east-1`.
- `IDS-Target` is a `t3.medium` Ubuntu instance. `IDS-Attacker` is a `t3.micro` Ubuntu instance.
- Both instances use the built-in `LabRole` IAM instance profile.
- Testing covers reconnaissance only (Nmap SYN scan).

## Team

| Member | Responsibility |
|---|---|
| **Syarief Choirul Anwar** | Final visualization and testing: Grafana installation, interactive dashboard queries, and the attack simulation (Nmap traffic) |
| **Hayqal Husein Alhabsyi** | Compute foundation: EC2 instances (`t3.medium` / `t3.micro`), Security Group firewall rules, IAM `LabRole` profile |
| **Made Nugraha Pradnyana** | Cloud-native security layer: GuardDuty activation, EventBridge interception rule, SNS email subscription |
| **Faris Arinanta** | Host-based detection layer: Suricata installation, custom `local.rules`, CloudWatch Agent log shipping |

Universitas Brawijaya, Computer Engineering, 2026.

## Architecture

**Pipeline 1: cloud-native (managed by AWS).** Traffic in the VPC is analysed by GuardDuty through VPC Flow Logs and CloudTrail events. When it sees an anomaly such as a port scan, the finding triggers an EventBridge rule, which publishes to the SNS topic `IDS-Alerts`, which emails the administrator.

**Pipeline 2: host-based (inside the target).** Packets reaching interface `ens5` are copied and analysed by Suricata against a custom rule. Matches are written to `/var/log/suricata/fast.log`. The Unified CloudWatch Agent tails that file and ships each new line to the CloudWatch log group `Suricata-Logs`. Grafana queries CloudWatch Logs and the EC2 `NetworkIn` metric to draw the dashboard.

## Repository layout

```
.
├── README.md
└── cloud-ids-suricata-guardduty/
    ├── config/
    │   ├── local.rules                      # custom Suricata rule (TCP SYN scan)
    │   ├── amazon-cloudwatch-agent.json     # ships fast.log to Suricata-Logs
    │   └── grafana-queries.md               # dashboard panel queries
    └── docs/images/                         # architecture diagram and screenshots
        └── src/architecture.svg
```

## Implementation

The build has six phases.

### Phase 1: EC2 infrastructure

1. In the EC2 console, create a key pair (RSA, `.pem`) named `kunci-proyek`.
2. Launch **IDS-Target**: Ubuntu Server, `t3.medium`, IAM instance profile `LabRole`, inbound rules for **22 (SSH)** and **3000 (Grafana)**.
3. Launch **IDS-Attacker**: Ubuntu Server, `t3.micro`, inbound rule for **22 (SSH)** only.

<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/ec2-instances-target.png" alt="EC2 instance list (IDS-Target selected)" width="85%"><br><em>Figure 1. EC2 instances for target and attacker (target details)</em></p>
<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/ec2-instances-attacker.png" alt="EC2 instance list (IDS-Attacker selected)" width="85%"><br><em>Figure 2. EC2 instances for target and attacker (attacker details)</em></p>
<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/iam-labrole.png" alt="IAM role LabRole" width="85%"><br><em>Figure 3. IAM instance profile `LabRole` on the target</em></p>
<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/sg-target.png" alt="Security group, target" width="85%"><br><em>Figure 4. Inbound rules, IDS-Target (ports 22 and 3000)</em></p>
<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/sg-attacker.png" alt="Security group, attacker" width="85%"><br><em>Figure 5. Inbound rules, IDS-Attacker (port 22)</em></p>
<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/key-pair.png" alt="Key pairs" width="85%"><br><em>Figure 6. Key pair `kunci-proyek` for SSH authentication</em></p>

### Phase 2: Amazon GuardDuty

Open GuardDuty and choose **Enable GuardDuty**. It starts analysing VPC Flow Logs and CloudTrail API activity with no configuration inside the instances.

<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/guardduty-summary.png" alt="GuardDuty summary" width="85%"><br><em>Figure 7. GuardDuty summary page after activation</em></p>

### Phase 3: Automatic notifications (SNS and EventBridge)

1. SNS → Topics → **Create topic** (Standard), name `IDS-Alerts`.
2. Create a subscription with protocol **Email** and confirm it from the inbox (status must show *Confirmed*).
3. EventBridge → Rules → **Create rule**. Event pattern: AWS service **GuardDuty**, event type **GuardDuty Finding**.
4. Set the rule target to the SNS topic `IDS-Alerts`.

<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/sns-subscriptions.png" alt="SNS subscriptions" width="85%"><br><em>Figure 8. SNS subscription list</em></p>
<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/eventbridge-rule.png" alt="EventBridge rule" width="85%"><br><em>Figure 9. EventBridge rule that routes GuardDuty findings to SNS</em></p>

### Phase 4: Suricata on the target

```bash
sudo apt update && sudo apt install suricata -y
sudo nano /etc/suricata/suricata.yaml        # change the capture interface from eth0 to ens5
sudo nano /etc/suricata/rules/local.rules    # add the rule from config/local.rules
sudo suricata-update --local /etc/suricata/rules/local.rules
sudo systemctl restart suricata
```

The custom rule raises an alert when one source sends five or more TCP SYN packets to the target within ten seconds:

```
alert tcp any any -> 172.31.86.190 any (msg:"SERANGAN NMAP TERDETEKSI!"; flags:S; threshold: type limit, track by_src, count 5, seconds 10; sid:1000001; rev:2;)
```

<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/suricata-install.png" alt="Suricata install and rule" width="85%"><br><em>Figure 10. Installing and configuring Suricata in the terminal</em></p>
<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/suricata-status.png" alt="Suricata service status" width="85%"><br><em>Figure 11. Suricata daemon running on the target</em></p>

### Phase 5: Unified CloudWatch Agent

```bash
sudo wget https://amazoncloudwatch-agent.s3.amazonaws.com/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb
sudo dpkg -i amazon-cloudwatch-agent.deb
# place config/amazon-cloudwatch-agent.json in the agent config directory, then:
sudo systemctl enable amazon-cloudwatch-agent
sudo systemctl start amazon-cloudwatch-agent
```

The agent tails `/var/log/suricata/fast.log` and ships it to the log group `Suricata-Logs`.

<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/cloudwatch-agent-status.png" alt="CloudWatch agent status" width="85%"><br><em>Figure 12. CloudWatch Agent running on the target</em></p>
<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/cloudwatch-log-groups.png" alt="CloudWatch log groups" width="85%"><br><em>Figure 13. Log group `Suricata-Logs` in CloudWatch</em></p>

### Phase 6: Grafana dashboard

```bash
sudo apt update && sudo apt install grafana -y
sudo systemctl enable --now grafana-server
```

Open `http://<target-public-ip>:3000` and sign in (**change the default `admin / admin` password immediately**). Add **Amazon CloudWatch** under *Connections → Data sources*, set the default region to `us-east-1`, and press *Save & test*. Then build the dashboard **Dashboard Keamanan IDS - GuardDuty** with three panels (full queries in [`config/grafana-queries.md`](cloud-ids-suricata-guardduty/config/grafana-queries.md)):

| Panel | Type | Purpose |
|---|---|---|
| Monitor Serangan Real-time | Time series | EC2 `NetworkIn` traffic volume |
| Live Alert Suricata | Logs | Latest 20 lines from `Suricata-Logs` |
| Top 5 IP Penyerang Terdeteksi | Bar gauge | Alert count per source IP |

<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/grafana-datasource.png" alt="Grafana data sources" width="85%"><br><em>Figure 14. CloudWatch data source in Grafana</em></p>
<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/grafana-datasource-test.png" alt="Grafana data source test" width="85%"><br><em>Figure 15. Data source connection test (metrics API and logs API both queried successfully)</em></p>
<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/grafana-dashboard.png" alt="Grafana dashboard" width="85%"><br><em>Figure 16. Grafana dashboard with the traffic graph and Suricata log panel</em></p>
<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/grafana-top5-gauge.png" alt="Top 5 bar gauge" width="85%"><br><em>Figure 17. Bar gauge panel, "Top 5 IP Penyerang Terdeteksi"</em></p>

## Red-team test and results

From `IDS-Attacker`, an aggressive TCP SYN scan of all 65,535 ports was launched against the target's private IP:

```bash
sudo nmap -Pn -sS -p 1-65535 -T4 -A -v 172.31.86.190
```

<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/nmap-scan.png" alt="Nmap scan from the attacker" width="85%"><br><em>Figure 18. Nmap SYN scan running from IDS-Attacker</em></p>

### Layer 1: GuardDuty, EventBridge and SNS

GuardDuty flagged the scan as a reconnaissance finding (`Recon:EC2/Portscan`). EventBridge caught the finding and SNS emailed the administrator, with the source IP, target resource and timestamp in the JSON payload.

<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/guardduty-findings.png" alt="GuardDuty findings" width="85%"><br><em>Figure 19. GuardDuty findings list after the scan</em></p>
<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/sns-email-1.png" alt="SNS email notification" width="85%"><br><em>Figure 20. Real-time email notification forwarded by SNS</em></p>
<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/sns-email-2.png" alt="SNS email payload" width="85%"><br><em>Figure 21. Second notification showing the finding payload (JSON)</em></p>

### Layer 2: Suricata, CloudWatch and Grafana

Suricata matched the SYN packets against `sid:1000001` and wrote them to `fast.log`. Within moments the lines appeared in the Grafana log panel, lined up with a spike in the `NetworkIn` graph.

<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/grafana-spike.png" alt="Grafana traffic spike during the scan" width="85%"><br><em>Figure 22. Traffic spike on the Grafana panel during the Nmap scan</em></p>
<p align="center"><img src="cloud-ids-suricata-guardduty/docs/images/grafana-live-alerts.png" alt="Live Suricata alerts in Grafana" width="85%"><br><em>Figure 23. Live Suricata alerts alongside the traffic graph</em></p>

The **Top 5** bar gauge aggregates alerts per source IP. In the recorded run the top entry (`172.31.91.13`) accounted for **126 alerts**, followed by 29, 2, 1 and 1. Besides the private addresses, the log panel also shows public source addresses reaching the instance, which is expected for an instance with port 3000 open to the internet.

### Summary

| Check | Result |
|---|---|
| GuardDuty detected the port scan | Yes, `Recon:EC2/Portscan` finding |
| EventBridge to SNS delivered an email | Yes, with IP, resource and timestamp |
| Suricata rule fired on SYN scan | Yes, alerts in `fast.log` |
| Logs reached CloudWatch and Grafana | Yes, correlated with the `NetworkIn` spike |
| Alert aggregation per source IP | Yes, Top 5 bar gauge |

These results come from a single test run on a lab instance and are not a detection-rate benchmark.

## Troubleshooting notes

- **SMS notifications rejected.** The AWS Academy student account restricts SMS delivery from SNS. Switching the subscription protocol to **Email** fixed it.
- **`MalformedQueryException` in Grafana.** It appeared when querying the brand-new log group over a wide time range. Setting the dashboard range to **Last 15 minutes** loaded the data correctly.
- **Interface name.** On AWS Ubuntu the interface is `ens5`, not `eth0`. Suricata must be pointed at `ens5` in `suricata.yaml`.

## Security notes

This is a lab setup. Before using anything similar for real:
- Change Grafana's default `admin / admin` credentials and restrict port 3000 to your own IP instead of `0.0.0.0/0`.
- Restrict SSH (port 22) to known addresses as well.
- Do not publish `.pem` key files, AWS account IDs, access tokens or personal email addresses. Screenshots in `docs/images/` come from a temporary lab environment.

## Future work

- Repeat the build on a standard AWS account so SNS SMS notifications can be used.
- Add Suricata rules for application-layer attacks (SQL injection) and DDoS patterns.
- Add an **Intrusion Prevention** step: an AWS Lambda function that blocks attacker IPs in the Security Group automatically.

## Author

Built by **Syarief Choirul Anwar** with Hayqal Husein Alhabsyi, Made Nugraha Pradnyana and Faris Arinanta.
