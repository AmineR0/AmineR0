# Wazuh security monitoring lab

I built a VMware lab to follow Windows security events from the endpoint to the Wazuh dashboard and see what I could actually investigate there.

## Architecture

```text
Windows 11 → Wazuh agent → Wazuh server on Ubuntu → Wazuh dashboard
```

## What I did

| Area | Work |
| --- | --- |
| Endpoint monitoring | Installed Wazuh on Ubuntu, connected the Windows 11 agent, and reviewed Windows security events in the dashboard. |
| Configuration checks | Used Security Configuration Assessment (SCA) to review which settings passed or failed the checks. |
| Vulnerability findings | Reviewed the findings Wazuh reported for the monitored endpoint. |
| Detection context | Explored how Wazuh maps detections to MITRE ATT&CK techniques. |

## Lab screenshots

**Windows Event Viewer.** I used the local Security log to inspect a successful logon (Event ID 4624) at the endpoint.

![Windows Event Viewer showing a successful logon event](assets/windows-event-viewer.jpg)

**Wazuh endpoint overview.** I used the agent overview to check endpoint status and review the configuration assessment and vulnerability findings.

![Wazuh endpoint overview with monitoring and assessment panels](assets/endpoint-overview.jpg)

**Wazuh Discover.** I used the event timeline to see when activity appeared in Wazuh and narrow down the time window for review.

![Wazuh Discover showing the event timeline](assets/wazuh-discover.jpg)

*Screenshots are cropped and redacted to remove device and account details.*

## Takeaway

Following the events from the endpoint to the dashboard made the difference clearer: an event records what happened, an alert calls attention to it, and a configuration or vulnerability finding points to something worth reviewing.
