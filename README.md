# Virtual Cybersecurity Homelab & SOC

Abram Hernandez | Chico State | CSCI 490 Senior Capstone

Overview

A virtual cybersecurity lab designed to simulate an enterprise network and provide hands-on experience with network security, vulnerability assessment, and centralized security monitoring.

## Network Architecture
![Network Architecture](screenshots/network-diagram.png)

## Virtual Infrastructure
![Proxmox](screenshots/proxmox.png)

## Docker Deployment
![Portainer](screenshots/portainer.png)

## Security Monitoring
![Wazuh Workflow](screenshots/wazuh-workflow.png)

![Docker Events](screenshots/docker-events.png)

![Firewall Alerts](screenshots/pfsense-alerts.png)

Technologies

Infrastructure: Proxmox, Hyper-V, pfSense, VLANs

Security: Wazuh, Kali Linux, Nessus

Containers: Docker, Portainer, MacVLAN

Vulnerable Targets: Metasploitable 2, DVWA, bWAPP, WebGoat

Implementation

Configured network segmentation and deployed six virtual machines.

Deployed intentionally vulnerable systems and web applications.

Integrated endpoint, Docker, and firewall monitoring with Wazuh.

Implemented a custom pfSense decoder and detection rule (100502).

Results

Successfully demonstrated centralized security monitoring, Docker event collection, and real-time firewall alert generation.
