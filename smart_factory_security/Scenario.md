# Zero-Trust Enterprise & Smart Factory Security Blueprint
## The Company: AegisPrecision Manufacturing
AegisPrecision builds high-precision mechanical components and industrial sub-assemblies. It operates across three physical and digital environments:

- **Corporate Headquarters:** Houses finance, HR, sales, procurement, engineering workstations, and internal IT servers. Employees use company laptops, occasionally bring personal or visitor devices, and rely on shared network switches and Wi-Fi.

- **Public Facing Presence (DMZ):** Hosts the company's public website, customer portal, and order/inquiry APIs. External users connect here from the untrusted internet.

- **Cloud Workspace:** Runs cloud-hosted applications (such as business productivity suites, collaboration tools, and cloud storage/compute workloads) accessed by staff and remote engineers.

- **Smart Factory Floor (OT / SCADA):** Contains automated assembly lines, robotic cells, sensors, and programmable controllers (PLCs / SCADA systems). Unlike office laptops, factory machines run continuous production schedules, often use specialised industrial protocols or older firmware, and cannot simply be rebooted or patched on a whim without risking physical damage, safety hazards, or costly line stoppages.
  
## The Problem Before Your Blueprint
Previously, AegisPrecision grew organically without strict boundaries:

- Network access between office systems, cloud accounts, and factory equipment was too open, meaning a single compromised account or device could reach sensitive areas (lateral movement).
- Unverified or misconfigured devices could connect too easily, and critical systems lacked strong identity verification, least-privilege access, and clear cloud ownership rules.
- Security alerts were scattered across separate tools rather than brought together for rapid detection, containment, and recovery.

**Your scenario:** sets up AegisPrecision right as you step in to replace that risky setup with a structured, layered security design and test it against a realistic attack.

## Act 1 of the Scenario: Designing the Protected Zones & Access Rules
In the first part of your scenario, establish how AegisPrecision separates its environments and controls who or what enters each one:

- Perimeter & DMZ Isolation: External internet traffic reaches public-facing services in the DMZ first, inspected by a Next-Generation Firewall (NGFW) using deeper traffic inspection rather than basic port/address checks alone. Direct, unrestricted paths from the public internet or the DMZ into the internal Corporate LAN or OT factory floor are blocked.
- Corporate LAN & Device Trust: Office switches and wireless access points enforce network access control (802.1X / RADIUS / NAC) and switch-port protections (such as Sticky MAC) so unauthorized devices or port-level attacks are stopped early, and non-compliant endpoints are quarantined or restricted before accessing internal resources.
- OT / SCADA Protection: Engineering and maintenance staff do not jump straight from an everyday office PC into factory controllers. Access to the OT environment passes through a tightly controlled checkpoint (Bastion / jump host), strict segmentation, and carefully scheduled maintenance windows tailored to industrial operations.
- Cloud Access & Governance: Employees sign in through centralized identity controls (SSO / MFA) with visibility into cloud app usage and data sharing (CASB), alongside a clear split between what the cloud provider secures and what AegisPrecision secures.

## Act 2 of the Scenario: The Attack Story (Step by Step)
Once the company layout and defenses are clear, walk through a concrete attack scenario so your reader sees how threats move and where your defenses intercept them:

- Reconnaissance & Threat Setup: An external threat actor (such as a financially motivated cybercriminal or organized group) researches AegisPrecision, tracks public vulnerabilities (CVSS severity) and threat intelligence feeds, and looks for the easiest entry point rather than fighting perimeter defenses head-on.
- Initial Access via Social Engineering: The attacker targets an employee—for example, someone in finance or vendor operations—using a tailored lure (spear phishing or pretexting, such as a fake urgent supplier invoice or payment update) designed to trigger urgency or trust.
- Malware Execution & Payload Delivery: The employee opens a malicious link or document containing a trojan dropper or ransomware payload that attempts to gain a foothold, execute unauthorized code, or encrypt files.
- Lateral Movement & Impact Goal: If unchecked, the attacker tries to move from the initial workstation toward high-value servers, cloud data, or the OT factory floor to steal data, demand ransom, or disrupt manufacturing.

## Act 3 of the Scenario: How Your Defenses Stop & Contain the Attack
Show the exact turning points where AegisPrecision's controls disrupt the attack rather than letting it run free:

- Preventive & Identity Barriers: Strong authentication (MFA), least-privilege roles (RBAC), encryption (PKI / TLS and secure password hashing), and network segmentation stop stolen credentials or a compromised DMZ/LAN host from freely reaching critical servers or factory controllers.
- Endpoint & Execution Controls: Endpoint defenses (such as sandboxing, host protection, and application control) catch suspicious files or behaviors early and isolate risky processes.
- Detection & Automated Response (SOC): Logs from network devices, endpoints, identity systems, and cloud services feed into a central SIEM, correlating suspicious sign-ins, unusual traffic, and malware alerts. Automated playbooks (SOAR) or analysts quickly isolate the affected host and block malicious indicators.
- Full Recovery & Improvement: The team moves cleanly through incident response stages—isolating (containment), removing the threat (eradication), restoring clean systems and verifying operations (recovery), and updating rules, awareness training, and architecture (lessons learned).
