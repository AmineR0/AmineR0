# Zabbix monitoring on a Dell server

I run Debian on a Dell server at home. I set up a Zabbix dashboard so I could see how the machine was doing without checking each metric separately.

## What the dashboard shows

| Metric | What I use it for |
| --- | --- |
| Uptime | See how long the server has been running since its last boot. |
| CPU usage | Check how busy the server is and spot spikes. |
| RAM usage | See how much memory is in use. |
| Disk usage | Track how much space the root filesystem is using. |
| Processes | See how many processes are running. |

## Dashboard in action

![Zabbix dashboard showing uptime, CPU, memory, disk, and process count](assets/dashboard.jpg)

The gauges show current usage. The line chart lets me compare CPU activity and available memory over time.

## Restart warning

![Zabbix Current problems panel reporting a recent restart](assets/restart-warning.jpg)

After a reboot, Zabbix listed a warning because the server had been up for less than ten minutes. The uptime widget and the warning show the same event from two angles: how long the server has been running and why Zabbix flagged it.

*The server address and connection details were removed from the public screenshots.*

This project is about **server health and resource usage**. My [Wazuh lab](../wazuh-lab/README.md) covers the other side: Windows security events and configuration findings.
