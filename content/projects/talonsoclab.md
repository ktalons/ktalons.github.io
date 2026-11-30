---
title: "TalonSocLab"
date: 2026-05-20
weight: 1
summary: "My home SOC, built in public with Wazuh, Sysmon, and Suricata. The foundation and hardening are complete, and a Sigma-based detection pack has been run against Atomic Red Team on a real endpoint, with every miss explained."
tags: ["SIEM", "Wazuh", "Detection Engineering", "MITRE ATT&CK", "Active Directory", "Honeynet", "OpenCTI", "Sigma", "Atomic Red Team", "Docker", "CASA"]
---

{{< pill "indev" >}}In Dev · Phase C{{< /pill >}}

**Repo:** [github.com/ktalons/talonsoclab](https://github.com/ktalons/talonsoclab)

TalonSocLab is my home SOC, built in public with Wazuh, Sysmon, and Suricata on real devices. Phases A and B are complete: the foundation and hardening, then a Sigma detection pack tested with Atomic Red Team on a real Windows endpoint. Phase C, Active Directory attack and defense, is next.

## What's in the repo

- **SOC foundation:** Sensor and agent setup, Docker configuration, and dashboards for the lab.
- **Hardening runbooks:** Log retention, failure alerts, credential rotation, and encrypted backups.
- **Detection engineering:** The noise baseline, Sigma rules ported to Wazuh and mapped to MITRE ATT&CK, the test cases behind each rule, an Atomic Red Team harness with its run records, and an ATT&CK coverage map built from live alerts, with a [writeup](https://github.com/ktalons/talonsoclab/tree/main/phase-b-detection) whose numbers anyone can recompute.

The lab is the telemetry side of [CASA](/projects/casa/). CASA can now build its intake from Wazuh alerts, and the live feed from the lab is still pending.
