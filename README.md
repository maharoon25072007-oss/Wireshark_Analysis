# Network Traffic Analysis Using Wireshark

## Project Overview
This project focuses on capturing and analyzing network traffic using Wireshark. The objective is to understand how devices communicate over a network by examining ARP, DNS, and HTTP packets.

The analysis identifies network devices, observes DNS queries and responses, and examines HTTP communication between clients and servers.

## Tools Used
- Wireshark
- ARP (Address Resolution Protocol)
- DNS (Domain Name System)
- HTTP (Hypertext Transfer Protocol)

## Analysis Performed

### 1. ARP Packet Analysis
ARP packets were analyzed to identify IP-to-MAC address mappings within the local network.

Observations:
- Identified the default gateway IP address: `172.21.0.1`.
- Identified its MAC address: `58:61:63:fa:8c:6b`.
- Observed ARP requests and replies.
- Identified devices communicating within the local network.

### 2. DNS Packet Analysis
DNS traffic was examined to understand how domain names are resolved into IP addresses.

Domains observed:
- dns.google
- clients4.google.com
- www.msftconnecttest.com
- ctldl.windowsupdate.com

Observations:
- DNS queries were sent to Google DNS servers.
- DNS responses contained resolved IP addresses.
- Both A and HTTPS DNS queries were observed.

### 3. HTTP Packet Analysis
HTTP packets were examined to understand communication between clients and web servers.

Observations:
- Identified an HTTP GET request for `/connecttest.txt`.
- Observed an HTTP 200 OK response.
- Identified Windows Update-related HTTP requests.
- Examined HTTP headers and communication details.

## Screenshots

The `screenshots` folder contains:

1. `ARP_Packets.png` – ARP requests and replies.
2. `DNS_packets.png` – DNS queries and responses.
3. `HTTP_Packets.png` – HTTP requests and responses.

## Conclusion

The project demonstrates practical network traffic analysis using Wireshark. By examining ARP, DNS, and HTTP packets, we can understand how devices communicate, how domain names are resolved, and how web requests are processed.

This project provides a foundation for network troubleshooting, traffic monitoring, and cybersecurity analysis.
