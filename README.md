# Snort IDS Integration with Wazuh SIEM

A hands-on blue-team lab integrating **Snort 3** network intrusion detection with **Wazuh SIEM** to collect, classify, and investigate network security alerts.

**Project type:** Defensive monitoring and detection engineering  
**Test scope:** Authorized lab traffic only  
**Validation:** ICMP and TCP SYN alerts successfully forwarded and classified.

## Overview

Snort inspects traffic on a monitored interface and writes alerts to a fast-alert log. The Wazuh agent monitors that log and forwards events to the Wazuh manager, where custom rules classify selected Snort messages.

`Controlled traffic → Snort 3 → Local signatures → alert_fast.txt → Wazuh Agent → Wazuh Manager → Custom rules → Dashboard`

## Lab architecture

| Component | Role |
|---|---|
| Kali Linux | Snort sensor and Wazuh agent |
| Windows 10 | Authorized test target |
| Ubuntu Server / AWS EC2 | Wazuh manager |
| Snort alert log | `/var/log/snort/alert_fast.txt` |

Use your own interface names, addresses, and agent details. The addresses in the SOP are examples from the original isolated lab and must be adapted.

## Detection scenarios

| Scenario | Snort SID | Wazuh rule | Level | Validation |
|---|---:|---:|---:|---|
| ICMP traffic | 1000001 | 100200 | 7 | Validated |
| TCP SYN traffic | 1000002 | 100201 | 8 | Validated |
| HTTP to TCP/80 | 1000003 | 100202 | 8 | Rule configured; separate test not claimed |

**Interpretation:** A TCP SYN match detects a packet pattern. It does not independently prove a port scan or malicious intent. Investigate alerts in context.

## Repository structure

```text
snort-wazuh-integration/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── LAB-SOP.md
│   └── TROUBLESHOOTING.md
├── snort/
│   ├── local.rules
│   └── snort.lua.example
├── wazuh/
│   ├── local_rules.xml
│   └── ossec-localfile.xml
└── screenshots/
    └── .gitkeep
```

## Quick start

1. Review [docs/LAB-SOP.md](docs/LAB-SOP.md) and use an authorized isolated lab.
2. Install Snort 3 and the Wazuh agent on the sensor.
3. Configure HOME_NET, the monitored interface, local rules, and fast-alert output.
4. Configure Wazuh agent collection of the Snort alert file.
5. Add and validate custom Wazuh rules on the manager.
6. Generate controlled ICMP and TCP SYN traffic.
7. Verify Snort logs, agent collection, and Wazuh dashboard events.

See [docs/LAB-SOP.md](docs/LAB-SOP.md) for the complete procedure.

## Configuration references

- [Snort local signatures](snort/local.rules)
- [Snort configuration example](snort/snort.lua.example)
- [Wazuh custom rules](wazuh/local_rules.xml)
- [Wazuh log collection stanza](wazuh/ossec-localfile.xml)

These are examples. Merge settings into your existing configuration; do not blindly overwrite a working configuration.

## Evidence

The `screenshots/` folder is reserved for genuine, sanitized lab screenshots. Add evidence for Snort configuration validation, local rules, ICMP and TCP SYN alerts, Wazuh agent log collection, Wazuh dashboard events (rules 100200 and 100201), and expanded event details.

Before uploading, redact public IP addresses, account identifiers, credentials, tokens, private keys, and unrelated personal information. Do not upload raw sensitive logs. No placeholder or fabricated screenshots are included.

## Validation summary

The lab demonstrated ICMP and TCP SYN alert generation by Snort and corresponding classification by Wazuh custom rules. The HTTP signature is included as a configured example; a separate successful HTTP test is not claimed.

## Safety and limitations

- Test only systems you own or are explicitly authorized to assess.
- Signatures are simple learning examples, not production-ready threat intelligence.
- An alert is an investigation lead, not a definitive verdict of compromise.
- Validate syntax and behavior against the versions in your environment.

## Author

**Faisal CyberX**  
GitHub: [@faisalcyberx](https://github.com/faisalcyberx)  
Medium: [Snort IDS Integration with Wazuh SIEM](https://faisalcyberx.medium.com/snort-ids-integration-with-wazuh-siem-4b88321ea3d2)

## License

MIT License. See [LICENSE](LICENSE).
