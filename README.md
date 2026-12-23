# 802.11-Authentication-and-Handshake-Lab

A defensive analysis of WPA2's handshake weakness and the configurations that mitigate it, conducted in an isolated home lab on my own equipment.

This lab explores WPA2 wireless authentication and the 4-way handshake process using a controlled home lab environment. Using Kali Linux and the aircrack-ng suite, monitor mode was enabled to analyze 802.11 traffic and capture a WPA2 handshake. The project examines how forced reauthentication can expose handshake material.


# Hardware & Software Used
OS: Kali Linux 2024.x (VMware Workstation)

Hardware: USB Wireless Adapter (Supports Monitor Mode & Packet Injection)

Tools: airmon-ng, airodump-ng, aireplay-ng, aircrack-ng, Wireshark

# Legal & Ethical Disclaimer
IMPORTANT: This repository and the documented procedures are for educational and authorized security testing purposes only.
Authorization: Never use these tools or techniques on any network, device, or infrastructure without explicit, written permission from the owner.
Legality: Unauthorized access to a computer network is a federal crime under the Computer Fraud and Abuse Act (CFAA) in the United States and similar laws globally.
Liability: The author of this repository assumes no liability for any misuse of this information. You are 100% responsible for your own actions.
Best Practices: Always conduct wireless audits in a controlled laboratory environment using hardware you own.

