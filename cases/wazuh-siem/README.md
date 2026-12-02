# Enterprise Wazuh SIEM Deployment and Development

[Русская версия](README.ru.md)

## 1. Project Objectives

The organization had no centralized SIEM platform for collecting, monitoring, and analyzing security events. Logs from servers, applications, network devices, and security solutions were not consolidated and were rarely monitored.

The main objective was to implement a centralized security monitoring platform that could scale over time, support custom detection rules, and automate event processing.

## 2. My Role

- Evaluated and selected the SIEM solution.
- Presented the business case to management.
- Designed the system architecture.
- Independently deployed Wazuh from scratch.
- Integrated event sources.
- Developed and adapted rules and decoders.
- Optimized system performance.
- Automated security reporting.
- Maintained and continuously improved the platform.

The project started in Q1 2024. The initial rollout took approximately six months alongside my regular responsibilities.

## 3. Architecture and Scale

The system runs on two servers, with Wazuh Manager and Dashboard on one server and Wazuh Indexer on a separate server.

```mermaid
flowchart LR
    Agents["250 Windows and Linux agents"] --> Manager
    Syslog["45 external syslog sources"] --> Manager
    subgraph Server1["Server 1"]
        Manager["Wazuh Manager"]
        Dashboard["Wazuh Dashboard"]
    end
    subgraph Server2["Server 2"]
        Indexer["Wazuh Indexer"]
    end
    Manager --> Indexer
    Dashboard --> Indexer
```

As of November 2026, the platform monitors:

- 250 Windows and Linux agents
- 45 external syslog sources
- 5 Check Point firewalls
- Cisco and MikroTik network devices
- 4 open-appsec WAF agents
- antivirus and DLP solutions.

## 4. Detection Engineering

I adapted the standard Wazuh detection mechanisms to the organization's infrastructure to improve detection quality.

The main areas of work included:

- Developing and refining Check Point rules and decoders.
- Customizing Windows Security Event detection rules.
- Integrating and processing Kaspersky CEF events.
- Configuring event processing for Linux, Postfix, and network devices.
- Creating exclusion rules for expected activity.
- Improving the clarity and usefulness of security notifications.

In total, I developed and adapted more than 1,500 rules and more than 1,000 decoders.

- **Kaspersky Security Center (CEF).** The decoder extracts the event type into `event_typee`. Rule `100702` uses that field to assign level 11 to a virus outbreak event. [Decoder](https://github.com/lasnet/wazuh/blob/fce979e332196ad4ff06f5794e48aaba56349682/Kaspersky%20CEF/custom-kaspersky_CEF_decoders.xml#L6-L13) · [Rule](https://github.com/lasnet/wazuh/blob/fce979e332196ad4ff06f5794e48aaba56349682/Kaspersky%20CEF/100700-100899-KSC-CEF.xml#L7-L22)
- **open-appsec WAF.** The decoder extracts `open-appsec.eventSeverity`. Rule `103101` assigns level 3 to `Info` events. The base rule, `103100`, is level 12. [Decoder](https://github.com/lasnet/wazuh/blob/fce979e332196ad4ff06f5794e48aaba56349682/WAF%20OpenAppSec/custom-openappsec_decoders.xml#L34-L38) · [Rules](https://github.com/lasnet/wazuh/blob/fce979e332196ad4ff06f5794e48aaba56349682/WAF%20OpenAppSec/103100-103149-openappsec.xml#L7-L16)

## 5. Performance Optimization

After updates to Wazuh components and agents, the volume of Windows events and server resource usage increased.

I analyzed raw events, identified low-value events, and configured selective filtering at the agent level.

Filtering decisions were based on security risk assessments and the need to maintain appropriate monitoring coverage.

## 6. Integrations and Automation

Additional implementations included:

- Critical security notifications via email and Telegram.
- VirusTotal integration for file hash checks.
- Centralized authentication through Keycloak SSO.
- Custom monitoring dashboards.
- Automated security reporting using Python and APIs.
- Automated reporting on package and operating system vulnerabilities.
- Regular critical vulnerability assessments and identification of potentially affected servers.

### Check Point IPS dashboard

This Wazuh dashboard shows Check Point IPS events by source, destination, and signature. IP addresses, URLs, and exact event timestamps are obscured.

![Anonymized Check Point IPS dashboard in Wazuh](assets/wazuh-dashboard-redacted.png)

## 7. Practical Results

During operation, the platform helped detect:

- Large-scale password brute-force attempts against email gateways.
- Large volumes of Active Directory authentication failures, including identification of their sources.
- Access attempts against network devices.
- Large-scale scanning activity based on IPS and WAF events.

Monitoring data supported security investigations, blocking sources of suspicious activity, and infrastructure troubleshooting.

## 8. Business Value

The project established a centralized security event monitoring platform.

Infrastructure engineers gained access to historical events for server troubleshooting. The Help Desk team could use Active Directory logs to investigate user-related issues.

The project also established a regular process for identifying critical vulnerabilities and assigning remediation tasks to the responsible engineers.

## 9. Lessons Learned

A successful SIEM implementation requires more than deploying a platform. It also requires continuous detection tuning, event quality management, and optimization of collected data volumes.

Wazuh made it possible to build a centralized monitoring platform without SIEM software licensing costs.

**Technology stack** Wazuh, Linux, Windows, Check Point, Cisco, MikroTik, open-appsec, Keycloak, Python, REST API, Syslog, CEF, VirusTotal.
