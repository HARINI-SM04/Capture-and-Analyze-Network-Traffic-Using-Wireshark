# Capture-and-Analyze-Network-Traffic-Using-Wireshark

# Task 5: Capture and Analyze Network Traffic Using Wireshark

## Objective

The objective of this task was to capture live network traffic and analyze different network protocols using Wireshark.

## Tools Used

* Wireshark
* Kali Linux

## Procedure

1. Installed and launched Wireshark.
2. Selected the active network interface (eth0).
3. Started packet capture.
4. Generated network traffic using ping commands and network services.
5. Captured packets and applied protocol filters.
6. Analyzed packet details and protocol behavior.
7. Saved the capture file in PCAPNG format.

## Protocols Identified

### ARP (Address Resolution Protocol)

ARP packets were observed while resolving IP addresses to MAC addresses on the local network. ARP helps devices communicate within the same network segment.

### NTP (Network Time Protocol)

NTP packets were captured during automatic time synchronization between the system and time servers. NTP ensures accurate system time across networks.

### ICMP (Internet Control Message Protocol)

ICMP packets were generated using the ping command. These packets are used for network diagnostics and connectivity testing.

## Findings

* ARP traffic was used for address resolution.
* NTP traffic was observed for clock synchronization.
* ICMP packets confirmed successful communication with external hosts.
* Packet details such as source address, destination address, protocol type, and packet length were analyzed.

## Conclusion

Wireshark successfully captured and analyzed network traffic. Multiple protocols including ARP, NTP, and ICMP were identified and examined. This task improved understanding of packet capture, protocol analysis, and network troubleshooting techniques.
