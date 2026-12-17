# Grafana panel queries

Dashboard name: **Dashboard Keamanan IDS - GuardDuty**
Data source: Amazon CloudWatch, default region `us-east-1`.

| Panel | Type | Data source | Query |
|---|---|---|---|
| Monitor Serangan Real-time | Time series | CloudWatch (Metrics) | Namespace `AWS/EC2`, metric `NetworkIn`, dimension `InstanceId` = IDS-Target |
| Live Alert Suricata | Logs | CloudWatch Logs, log group `Suricata-Logs` | `fields @timestamp, @message \| sort @timestamp desc \| limit 20` |
| Top 5 IP Penyerang Terdeteksi | Bar gauge (horizontal) | CloudWatch Logs, log group `Suricata-Logs` | `stats count(*) as Total_Serangan by src_ip` (top 5) |

Tip: set the dashboard time range to **Last 15 minutes** while testing. A freshly created
log group has no older data, and a wide range triggers `MalformedQueryException`.
