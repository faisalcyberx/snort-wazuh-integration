# Troubleshooting

## Snort does not start

Validate the configuration and confirm the interface name:

```bash
sudo snort -T -c /etc/snort/snort.lua
ip addr
```

Check that the local rules file exists and is included in the existing IPS configuration.

## No Snort alert appears

- Confirm Snort is listening on the interface receiving the test traffic.
- Confirm the target subnet is included in HOME_NET.
- Confirm protocol, direction, and destination port match the signature.
- Inspect the Snort console and alert log.
- Avoid starting duplicate Snort processes on the same interface.

## Fast-alert file is empty

Ensure the existing configuration enables file output:

```lua
alert_fast = { file = true }
```

Then inspect the directory and log:

```bash
sudo ls -l /var/log/snort/
sudo tail -n 10 /var/log/snort/alert_fast.txt
```

Check file permissions and the configured output path.

## Wazuh agent is not collecting the log

Confirm the localfile block is inside the existing ossec_config root:

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/snort/alert_fast.txt</location>
</localfile>
```

Restart and inspect:

```bash
sudo systemctl restart wazuh-agent
sudo systemctl status wazuh-agent
sudo grep -F "alert_fast.txt" /var/ossec/logs/ossec.log
```

Ensure the file exists and is readable by the agent.

## Custom Wazuh rule does not match

- Search for the exact Snort message in the dashboard.
- Ensure the Wazuh match text is identical to the log message.
- Validate rules with `sudo /var/ossec/bin/wazuh-analysisd -t`.
- Check for rule ID conflicts.
- Restart the manager after successful validation.

## Nmap reports filtered ports

A filtered result often means a firewall did not send a response. It does not prove the sensor failed to see SYN packets. Check Snort logs and Wazuh events independently.

## Avoid false conclusions

ICMP traffic is not automatically an attack. A TCP SYN alert is not proof of a completed scan. Correlate source, destination, time, packet context, and other telemetry before escalating.
