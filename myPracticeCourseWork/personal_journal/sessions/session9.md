<img width="2595" height="1335" alt="VPN 1" src="https://github.com/user-attachments/assets/7057c56f-be12-42af-b50c-56ddc4fe5a44" />
[Personal Learning Record](../personalReflection.md) | [Session Notes](README.md)

# Session 9

## Topics covered

*OPNsense VPN*

OPNsense is an open-source firewall and routing platform based on FreeBSD. It handles firewall rules, routing, DHCP, DNS and VPNs. A VPN (Virtual Private Network) creates an encrypted tunnel across an untrusted network such as the internet, so remote users or separate sites can reach a private network securely. OPNsense supports several VPN types, including OpenVPN, IPsec and WireGuard.

In this lab an OPNsense firewall was deployed and its web dashboard used to review system status, interfaces, the WAN gateway, firewall activity and running services (including the DHCPv4 server) as a base for configuring the VPN.

## Personal Notes and research following this session

**How this is used in a real working environment:** Businesses use VPNs to let staff work remotely and to link branch offices to head office securely. OPNsense is a common low-cost alternative to commercial firewall appliances.

https://docs.opnsense.org/manual/install.html

## Exercises and results

![OPNsense Lobby dashboard](images/s9-opnsense-dashboard.png)

<img width="2595" height="1335" alt="VPN 1" src="https://github.com/user-attachments/assets/2b838cc9-6562-499e-b2fb-5b0b72980a1b" />



*The OPNsense dashboard showing system information, gateway, firewall statistics and services.*

## Summary of learning

I learned what OPNsense does as an open-source firewall and router, and how a VPN provides an encrypted tunnel for secure remote access. Exploring the dashboard showed me where to check the system, gateway, firewall activity and services, which is the starting point for configuring the VPN.
