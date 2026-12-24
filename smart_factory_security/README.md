# Zero-Trust Enterprise & Smart Factory Security Blueprint
## [Scenario](./Scenario.md)

## What is AegisPrecision?
AegisPrecision is an organisation which manufactures high-precision machine components for various other large machines and assembly lines. They are an old company which is still managing their computerised work on old methods and architecture without upgrading it to new ones according to the industry standards and compliance. 

## What's the Problem?
They operate in three physical and logical environments(cloud, industry, and demilitarised zone). We need to see and simulate each and every environment and their connection with each other and other technologies to find out loopholes in the system and upgrade it to the advanced architecture and methods to make it safer.

They do not have fixed rules for access controls, have no separation between different department and do not use modern technologies for security. Along with security alerts, they also have problems in authentication, Least privilege methods, and flawed architecture on which their system is situated.

## What I am Building?
I will rebuild the architecture of AegisPrecision according to their environments using the industry standards and compliances taught in Fortinet NSE 1 certification. I will implement encryptions, authentications, and other methods where needed to make AegisPrecision environments safer from cybersecurity threats. I will create a report and map the whole picture using diagrams to explain the architecture and methods used in this. 

## Zones in the Infrastructure
### Corporate Headquarters 
This zone consist of offices for the departments (HR, sales, procurement, IT, etc.) within the organisation. This zone provides the space for employees to work while coordinating with each other’s department efficiently. 

All the departments are in the specified small area so they are connected with physical and virtual LAN for fast and quick connectivity and communication between their systems. Employees use personal and company laptops both and they use Wi-Fi for connection.

Only authorised personals within the departments are authorised to use their systems and other technologies but, as authentication and authorisation policies are not that much strong then anyone could access them with good level of understanding and knowledge of company and technologies.

### Demilitarised Zone
This zone will be used to separate each department from external networks like a secure perimeter architecture with network segmentation. All the connection internal to external and vice versa will go through this zone and this will be implemented in every other zone like Corporate headquarters, cloud, and smart factory floor.

Devices like Bastion devices, firewalls, and other security related devices and tools will be used in this zone to protect the internal network from external threats.

These devices are managed by security teams like SOC analysts, network security engineers, etc.

### Cloud Workspace
This is a cloud workspace area which is a PaaS (Platform as a Service) service where the organisation has hosted their productivity softwares and other management tools for better availability, fault tolerance and cost efficiency.

They are allowed to be accessed by staff and remote engineers.

### Smart Factory Floor (Operational Technology)
It is a combination of hardware and software in industrial site which is used to monitor and manage physical devices, industrial machines, and infrastructure. This zone needs to be in 0 down time and needs outmost security to prevent any personal or organisation safety risks.

Use PLCs and SCADA systems To control the machinery effectively and efficiently. These systems keep the assembly line automated to reduce manpower and faults with fast delivery of products. 

A set of OT security, manager, and other factory workers keep monitoring the process for any unusual behaviour and changes in process.

## Traffic Rule Table

- Corporate Headquarters = CH
- Demilitarised Zone = Main Zone name + DMZ 
- Cloud Workspace = Cloud
- Smart Factory Floor = OT

| From Zone | To Zone | Gatekeeper Device | Allow or Block + Why |
| :---: | :---: | :---: | :---: |
| CH | CH DMZ | NGFW + DLP | Allow to only specific defined sites with everything explicit and block the connection if Data leak found. **Why:** To enforce staff to accessing only specific kinds of things and sending connections to related areas and prevent the data leak |
| CH DMZ | Cloud DMZ | Cloud Based WAF + CASB(Cloud Access Security Broker) + Cloud Native Firewall | Properly implementing authentication along with authorisations in it with active filtering of all the traffic through cloud based firewall which also helps in creating separate network of protected and public network |
| CH DMZ | CH | Jump Box | keep track of all the logs sent from DMZ to CH and vice versa with low authority and high network performance |
| CH DMZ | OT DMZ | NGFW + WAF | allow authorised connections from trusted sources while implementing zero trust policies |
| CH DMZ | Public | DLP + NGFW + WAF | allow only limited and authorised amount of information to leave by implementing network enforcement, content filtering, and data leak prevention |
| Cloud | Cloud DMZ | CLoud Based WAF + Cloud Native Firewall + DLP | Prevent data leak and other filters along with enforcement list by content filtering. |
| Cloud DMZ | CH DMZ | NGFW + WAF | Filter out the unexpected data, see the validation of the connection |
| Cloud DMZ | Cloud | Jump Box | Keep track of all the logs sent from DMZ to Cloud and vice versa |
| Cloud DMZ | OT DMZ | NGFW + WAF | Filter out the unexpected data and stops the malicious requests and files |
| Cloud DMZ | Public | DLP + CFW + WAF | Allow the content filtering along with valid requests |
| OT | OT DMZ | NGFW + DLP | Logs the data transfer happened with proper validation through firewall and a security guard to check for data leak |
| OT DMZ | Cloud DMZ | Bastion Device + Cloud Based WAF + Cloud Native Firewall + CBSB + Reverse Proxy | allow connecting to the internal server and departments through proper authentication and authorisation with proper blocking of suspicious behaviours and malicious requests |
| OT DMZ | OT | Jump Box + Proxy + FireWall | Each and every department consist their own firewall according to their needs along with forward proxy which will enforce some rules and jump box for logging and connecting with dmz |
| OT DMZ | CH DMZ | NGFW + WAF + Bastion device | blocks unauthorised and suspicious connections |
| OT DMZ | Public | DLP + NGFW + WAF | Allow request to outside after proper content filtering and network enforcement |
| Public | CH DMZ | Bastion Device + NGFW + WAF + NAC | authenticate, authorise, and properly verify before taking any network in |
| Public | Cloud DMZ | Reverse Proxy + CFW + WAF + CASB | all proper load distribution and only allow the normal traffic otherwise dropped |
| Public | OT DMZ | NGFW + WAF + NAC | Block every connection coming from outside except remote authorised individuals |

- **Internal Department Separation:** Inside the organisations department are divided using logical and physical network segmentation like HR, Sales, IT, and other departments consist different network connected by Jump box between them along with logical segmentation using VLAN to create more isolated networks between certain areas and for any other purposes.
- **Checking Unknown & Personal Devices:** Using IEEE 802.1x standard authentication and authorisation in every zone and department of the organisation to keep zero trust architecture. And using NAC and Isolated networks before adding any new endpoints or devices to network and managing them.
- **Safe Access to Factory Floor:** Using Bastion Device and other firewall access controls we could prevent unauthorised access in this area.

## Attack vs. Defence Walkthrough

**Cyber Kill chain Framework for an attacker trying to get unauthorised access inside the office system and shut down the factory**

Step 1 - Reconnaissance: Attacker will go through every publicly find information about AegisPrecision software, people, and other stuff. He will gather it from public information and the information provided by the company and its employees. This will only be Indirect Reconnaissance which is done without making direct contact with the target. Attacker will determine which attack he needs to go with to get the highest chances for success. After getting that security of this company is lousy, he could also try for direct reconnaissance the measure the softwares versions and types along with open ports and which path will be good for attack.

Step 2 - Weaponisation: 
