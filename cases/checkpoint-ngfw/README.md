# Enterprise Network Security Infrastructure with Check Point NGFW

[Русская версия](README.ru.md)

## 1. Project Objectives

The project focused on securing a distributed corporate infrastructure, protecting the network perimeter and public-facing services, controlling traffic between network segments, and enabling secure connectivity between offices and data centers.

Additional objectives included secure remote access for employees, control of outbound user internet traffic, prevention of network attacks, and protection of corporate email.

## 2. My Role

I have worked with Check Point solutions since 2020. My responsibilities include:

- Designing network security architecture.
- Deploying physical and virtual security gateways.
- Deploying Security Management Servers.
- Configuring high-availability ClusterXL deployments.
- Designing and maintaining security policies.
- Configuring site-to-site and remote access VPNs.
- Implementing Threat Prevention mechanisms.
- Securing and controlling outbound user internet traffic.
- Troubleshooting network issues and optimizing performance.
- Upgrading and migrating infrastructure components.
- Integrating with SIEM and automating security reporting.

## 3. Architecture and Scale

As of November 2026, the infrastructure I maintain includes:

- 1 Security Management Server.
- 5 logical security gateway deployments, including a two-node ClusterXL cluster.
- 1,500+ firewall rules.
- 2,000+ network objects.
- 500+ user workstations.
- 5 security policy packages.
- 4 site-to-site IPsec VPN tunnels.
- 250+ remote access VPN connections per day.

Security gateways are distributed across office locations and data centers. Configurations and security policies are managed centrally.

The diagram uses three offices and two data centers as illustrative locations. The five logical gateway deployments include one two-node ClusterXL deployment. Gateway placement and form factors are generalized.

```mermaid
flowchart TB
    SC["SmartConsole"] --> SMS["Security Management Server"]
    SMS -. Management .-> G1
    SMS -. Management .-> G2
    SMS -. Management .-> G3
    SMS -. Management .-> G4
    SMS -. Management .-> G5
    subgraph O1["Office 1"]
        G1["Check Point NGFW"] --- U1["Users / Workstations"]
    end
    subgraph O2["Office 2"]
        G2["Check Point NGFW"] --- U2["Users / Workstations"]
    end
    subgraph O3["Office 3"]
        G3["Check Point NGFW"] --- U3["Users / Workstations"]
    end
    subgraph D1["Data Center 1"]
        G4["Check Point NGFW"] --- S1["Servers / DMZ / Public Services"]
    end
    subgraph D2["Data Center 2"]
        G5["Check Point NGFW"] --- S2["Servers / DMZ / Public Services"]
    end
```

I have hands-on experience with Check Point Gaia R77.30, R80.10, R81, R81.10, and R81.20.

## 4. Firewall Policy Management

I designed and implemented access control policies to regulate communication between corporate network segments.

The main areas of work include:

- Separating user and server networks.
- Protecting public-facing services and DMZ environments.
- Implementing granular network access controls.
- Managing network objects and groups.
- Reviewing firewall rules based on hit counts.
- Removing unused rules.
- Adapting policies to business and security requirements.

## 5. VPN Engineering

I implemented site-to-site IPsec VPN tunnels to provide secure connectivity between locations. My experience includes Check Point interoperability with MikroTik, Cisco, and strongSwan.

For employee remote access, I implemented Remote Access VPN, Mobile Access, and SSL Network Extender.

I also implemented security compliance checks for remote workstations.

## 6. User Internet Access Security

I implemented comprehensive policies to control and inspect outbound user internet traffic.

The Access Control policy uses:

- URL Filtering — controlling access to websites based on categories.
- Application Control — identifying applications and applying granular access restrictions.
- Content Awareness — controlling transferred content and applying appropriate restrictions.

Outbound user internet traffic is also inspected by Threat Prevention mechanisms:

- Anti-Virus — detecting and blocking malicious files and resources.
- Anti-Bot — detecting and blocking communication with command-and-control (C&C) infrastructure.

HTTPS Inspection was implemented to inspect encrypted traffic.

I distributed the corporate certificate to workstations through Group Policy (GPO) and configured HTTPS inspection policies and exceptions for selected resources, applications, and systems, taking business requirements and service compatibility into account.

## 7. Threat Prevention

I developed custom Threat Prevention profiles for different network segments, taking traffic characteristics and the requirements of protected systems into account.

The deployed Software Blades include:

- IPS.
- Anti-Virus.
- Anti-Bot.
- Threat Emulation.

IPS profiles were tailored to different traffic directions:

- External → DMZ.
- DMZ → Internal Servers.
- Users → Internal Servers.

Separate Anti-Virus and Anti-Bot profiles were configured for HTTP, HTTPS, DNS, and inter-segment traffic.

Deep inspection is applied to outbound user internet traffic in the relevant security profiles.

For Threat Emulation, I developed separate file analysis profiles with configurable file types and exceptions.

## 8. Email Security Implementation

Before centralized inbound email inspection was introduced, malicious attachments were periodically detected by endpoint antivirus software on user workstations.

To reduce the risk of malicious file delivery, I implemented Check Point MTA and integrated it with the existing email infrastructure.

Inbound email reaches the Check Point gateway through Postfix. For attachments selected for emulation, the gateway sends the file to the Threat Emulation cloud sandbox and waits for the verdict. If the checks pass, the gateway forwards the email with its attachment to Microsoft Exchange.

```mermaid
flowchart LR
    IN["Internet"] -->|SMTP via Postfix| MTA["Check Point MTA"]
    MTA -->|If approved| EX["Microsoft Exchange"]
    MTA <-.->|Attachment / verdict| TE["Threat Emulation<br/>Cloud sandbox"]
```

The implementation included:

- Antivirus inspection of incoming email.
- Attachment and link inspection.
- Sandbox analysis of suspicious files using Threat Emulation.
- Blocking potentially dangerous attachment file types.
- Custom security profiles.

The average mail processing volume is more than 4,500 messages per day.

### Monthly MTA Security Report

The table covers a separate one-month reporting period. File type blocks reflect attachment policy enforcement.

| Metric | Count |
| --- | ---: |
| Total processed | 115,019 |
| Delivered | 113,590 |
| Blocked | 1,429 |
| File Type Filtering | 1,302 |
| Anti-Virus | 121 |
| Threat Emulation | 6 |
| Block rate | 1.24% |

After deployment, endpoint monitoring showed a reduction in malicious file detections on user workstations.

## 9. Troubleshooting and Performance Optimization

For network troubleshooting and performance analysis, I used:

- `cpview`
- `fw monitor`
- `tcpdump`
- `fwaccel`
- Gaia CLI diagnostic tools.

The main tasks included packet flow analysis, identifying traffic drop causes, VPN troubleshooting, investigating high resource utilization, and working with traffic acceleration mechanisms.

## 10. Upgrades and Migrations

As part of infrastructure maintenance, I applied Jumbo Hotfix updates and migrated physical and virtual gateways, clusters, and management servers between Gaia versions.

When planning changes, I considered component compatibility, business service availability, and the need to minimize disruption to users.

## 11. SIEM Integration and Automation

Check Point security events were integrated with the corporate Wazuh SIEM platform.

I developed custom rules and decoders to process security events, along with specialized monitoring dashboards and automated reports on IPS and other security events.

## 12. Results

The work delivered:

- Centralized network security policy management.
- Granular network access control.
- Protection of public-facing services.
- Control of user access to websites and applications.
- Inspection of user traffic for malicious content and network threats.
- Control of transferred data.
- Secure connectivity between locations.
- Secure remote access for employees.
- Centralized monitoring of network attacks.
- Reduced risk of delivering dangerous email attachments.

**Technology Stack:** Check Point Gaia, NGFW, SmartConsole, Security Management Server, ClusterXL, SecureXL, IPS, Anti-Virus, Anti-Bot, Threat Emulation, Application Control, URL Filtering, Content Awareness, IPsec, Remote Access VPN, HTTPS Inspection, MTA, Postfix, Microsoft Exchange, Wazuh, Python.
