# Wazuh security monitoring lab

I built this lab to see what happens between an event on a Windows machine and the alert I see in a security dashboard.

## Setup

I ran two virtual machines in VMware: an Ubuntu machine running Wazuh and a Windows 11 machine running the Wazuh agent.

```text
Windows 11 → Wazuh agent → Wazuh server on Ubuntu → Wazuh dashboard
```

## What I did

- Installed Wazuh on Ubuntu and connected the Windows 11 agent so the server could collect events from the endpoint.
- Used the dashboard to review Windows security events and investigate activity from the lab.
- Explored **Security Configuration Assessment (SCA)** to see which settings passed or failed configuration checks.
- Reviewed **vulnerability detection** findings and explored how Wazuh maps detections to **MITRE ATT&CK**.

## What I learned

The most useful part was following an event from the Windows machine to the dashboard. It helped me understand how an endpoint event becomes something a defender can investigate, and how an alert differs from a configuration or vulnerability finding.
