# Lab SOP: Snort IDS Integration with Wazuh SIEM

**Author:** Faisal CyberX  
**Purpose:** Configure Snort 3 on a Linux sensor, forward alerts through the Wazuh agent, and classify selected events with custom Wazuh rules.

## 1. Scope and topology

This procedure is for an authorized, isolated lab.

| System | Function |
|---|---|
| Kali Linux | Snort 3 sensor and Wazuh agent |
| Windows 10 | Test target |
| Ubuntu Server / AWS EC2 | Wazuh manager |

Example values from the original lab:
- Kali Host-Only interface: `eth1`, `192.168.56.102/24`
- Windows Host-Only address: `192.168.56.1/24`
- Snort log: `/var/log/snort/alert_fast.txt`

Replace these values with your own. Identify Linux interfaces with `ip addr`; identify the Windows address with `ipconfig`.

## 2. Verify connectivity

From Kali:

```bash
ping -c 4 <WINDOWS_TARGET_IP>
```

From Windows, if required:

```cmd
ping <KALI_SENSOR_IP>
```

Use the Host-Only addresses and ensure the host firewalls permit the lab test.

## 3. Install and verify Snort

Install Snort 3 using the method appropriate for your distribution, then verify:

```bash
snort -V
```

The original lab used Snort 3.12.2.0; versions may differ.

## 4. Configure Snort network variables

Edit `/etc/snort/snort.lua` and set the protected lab subnet:

```lua
HOME_NET = '192.168.56.0/24'
EXTERNAL_NET = 'any'
```

Use your own subnet. Ensure the existing IPS configuration includes `/etc/snort/rules/local.rules`. Example include syntax:

```lua
ips =
{
    include = '/etc/snort/rules/local.rules'
}
```

Merge this into the existing IPS configuration; preserve the rest of the distribution's configuration.

## 5. Add custom Snort rules

Edit `/etc/snort/rules/local.rules`:

```text
alert icmp any any -> $HOME_NET any (msg:"LAB ICMP Traffic Detected"; sid:1000001; rev:1;)
alert tcp any any -> $HOME_NET any (flags:S; msg:"LAB TCP SYN Traffic Detected"; sid:1000002; rev:1;)
alert tcp any any -> $HOME_NET 80 (msg:"LAB HTTP Traffic Detected"; sid:1000003; rev:1;)
```

These are broad learning signatures. The TCP rule matches SYN packets; it does not independently prove a scan or malicious activity.

Validate:

```bash
sudo snort -T -c /etc/snort/snort.lua
```

Resolve errors before proceeding.

## 6. Enable fast-alert file output and start Snort

In the existing `/etc/snort/snort.lua`, ensure fast-alert file output is enabled:

```lua
alert_fast = { file = true }
```

Do not duplicate an existing setting. Validate again:

```bash
sudo snort -T -c /etc/snort/snort.lua
sudo mkdir -p /var/log/snort
```

Start Snort on the sensor interface:

```bash
sudo snort -c /etc/snort/snort.lua -i <SENSOR_INTERFACE> -A alert_fast
```

In the original lab, the interface was `eth1`. Keep Snort running in this terminal while generating test traffic from a second terminal. Do not start a duplicate process.

## 7. Verify Snort log output

In another Kali terminal:

```bash
sudo tail -n 10 /var/log/snort/alert_fast.txt
```

Confirm alerts are written after traffic is generated.

## 8. Configure Wazuh agent collection

On Kali, back up and edit the existing agent configuration:

```bash
sudo cp /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.bak
sudo nano /var/ossec/etc/ossec.conf
```

Add this inside the existing `<ossec_config>` root element:

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/snort/alert_fast.txt</location>
</localfile>
```

Do not add a second root element or duplicate the stanza. Restart and check the agent:

```bash
sudo systemctl restart wazuh-agent
sudo systemctl status wazuh-agent
sudo grep -F "alert_fast.txt" /var/ossec/logs/ossec.log
```

## 9. Add Wazuh custom rules

On the manager, back up and edit `/var/ossec/etc/rules/local_rules.xml`:

```bash
sudo cp /var/ossec/etc/rules/local_rules.xml /var/ossec/etc/rules/local_rules.xml.bak
sudo nano /var/ossec/etc/rules/local_rules.xml
```

Merge the following group into the existing XML ruleset. Preserve existing rules and confirm these IDs are unused:

```xml
<group name="snort,network,ids,">
  <rule id="100200" level="7">
    <match>LAB ICMP Traffic Detected</match>
    <description>Snort IDS: ICMP network traffic detected</description>
  </rule>
  <rule id="100201" level="8">
    <match>LAB TCP SYN Traffic Detected</match>
    <description>Snort IDS: TCP SYN traffic detected</description>
  </rule>
  <rule id="100202" level="8">
    <match>LAB HTTP Traffic Detected</match>
    <description>Snort IDS: HTTP traffic detected</description>
  </rule>
</group>
```

Validate and restart the manager:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
sudo systemctl status wazuh-manager
```

Proceed only if validation succeeds and the manager is active.

## 10. ICMP detection test

With Snort running in the first terminal, generate controlled traffic from Kali in a second terminal:

```bash
ping -c 5 <WINDOWS_TARGET_IP>
sudo tail -n 10 /var/log/snort/alert_fast.txt
```

In Wazuh Threat Hunting / Events, search for `LAB ICMP Traffic Detected`. Expected custom rule: **100200**, level **7**.

## 11. TCP SYN detection test

Keep Snort running in the first terminal. Open a second Kali terminal and scan only your authorized Windows lab target:

```bash
nmap -sS -Pn -p 1-100 <WINDOWS_TARGET_IP>
sudo tail -n 10 /var/log/snort/alert_fast.txt
```

In Wazuh Events, search for `LAB TCP SYN Traffic Detected`. Expected custom rule: **100201**, level **8**. A filtered Nmap result may indicate that a firewall did not respond; it does not prove Snort failed to observe the SYN packets.

## 12. Monitor and investigate alerts

Inspect agent name/ID, Wazuh rule ID and level, timestamp, original Snort message (`full_log`), source/destination IPs and ports where available, and log location. Correlate timestamps with the controlled test. ICMP and TCP SYN traffic are not inherently malicious.

## 13. Final end-to-end validation

Review the completed ICMP and TCP SYN tests and verify each stage:

1. Traffic reaches the Snort sensor.
2. Snort processes traffic on the monitored interface.
3. A matching local Snort signature generates an alert.
4. The alert is written to `alert_fast.txt`.
5. The Wazuh agent monitors and forwards the log.
6. The manager processes the event.
7. A custom Wazuh rule classifies it.
8. The event appears in the dashboard.

| Test | Snort SID | Wazuh rule |
|---|---:|---:|
| ICMP | 1000001 | 100200 |
| TCP SYN | 1000002 | 100201 |

Capture a dashboard view showing both rule IDs and supporting Snort log evidence.

## 14. Evidence checklist

Add genuine, sanitized screenshots to `screenshots/`:

- `01-lab-environment.png`
- `02-network-connectivity.png`
- `03-snort-version.png`
- `04-snort-configuration-validation.png`
- `05-custom-snort-rules.png`
- `06-snort-ids-running.png`
- `07-wazuh-agent-integration.png`
- `08-wazuh-custom-rules.png`
- `09-icmp-detection.png`
- `10-tcp-syn-detection.png`
- `11-wazuh-alert-investigation.png`
- `12-final-end-to-end-validation.png`

Do not fabricate or use placeholder evidence. Redact credentials, tokens, public IPs, account identifiers, and unrelated personal information.

## 15. Cleanup

Stop the foreground Snort process with `Ctrl+C` when testing is complete. If removing temporary rules, back up the configuration first and remove only the entries added for this lab.
