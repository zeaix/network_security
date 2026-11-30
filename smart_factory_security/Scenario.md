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

[Check out My solution](./smart_factory_security/README.md)
