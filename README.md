Project: Home Network Security Hardening
Objective: To conduct a comprehensive security overhaul of a standard home network to defend against common threats and apply foundational cybersecurity principles in a practical environment.

Project Summary
As a self-directed initiative, I redesigned and hardened my home network to move beyond default, insecure configurations. This project involved researching common vulnerabilities and implementing layered security controls.

Key Implementations & Skills Demonstrated:
Firewall Configuration:

Moved beyond basic NAT to implement explicit deny-all ingress rules, only allowing specific, necessary traffic.

Monitored and restricted egress traffic to prevent potential command-and-control (C2) communication.

Network Segmentation:

Utilized VLANs to logically separate the network into three distinct zones:

Trusted Zone: For personal computers and trusted devices.

IoT Zone: For smart home devices (e.g., smart speakers, TVs) which are often less secure. Devices in this zone cannot initiate connections to the Trusted Zone.

Guest Zone: A completely isolated network for visitors with internet access only.

Access Control:

Located and changed all default administrative credentials on the router and other network devices.

Disabled insecure management protocols like Telnet and non-essential services like UPnP.

Monitoring & Logging:

Enabled verbose logging on the router to capture traffic data.

Practiced basic log analysis to identify normal vs. anomalous traffic patterns.

Protective DNS:

Implemented a network-wide DNS sinkhole using Pi-hole to block ad-trackers and domains associated with malware and phishing campaigns before a connection is ever established.

Outcome: This project significantly improved the security posture of the network and provided invaluable hands-on experience with fundamental network security controls that are directly applicable to a Security Operations Center (SOC) environment.
