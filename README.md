Cyber Security Internship – Task 1
Scan Your Local Network for Open Ports Using Nmap

1. Objective
The objective of this task is to discover active devices and open ports in a local network using Nmap. It helps understand network exposure, running services and basic network security risks.

2. Tools Used
- Kali Linux
- Nmap 7.99.1
- Wireshark (optional; not used in this scan)
- xsltproc (to convert XML scan results into HTML)

3. Network Information
- Network Interface: eth0
- IP Address: 10.0.2.15
- Subnet Mask: 255.255.255.0
- Network Range: 10.0.2.0/24
- Default Gateway: 10.0.2.2

The scan was performed in the VirtualBox NAT network.

4. Commands Used

**Check Nmap version**

nmap --version


**Find IP address**

ip addr


**Check network route**

ip route


**Discover active hosts**

sudo nmap -sn 10.0.2.0/24


**Perform TCP SYN scan and service detection**

sudo nmap -sS -sV 10.0.2.2 10.0.2.3 -oN scan_results.txt


**Save XML scan results**

sudo nmap -sS -sV 10.0.2.0/24 -oX scan_results.xml


**Convert XML into HTML**

xsltproc scan_results.xml -o scan_results.html


5. Results

Host discovery identified three active IP addresses:

- 10.0.2.2
- 10.0.2.3
- 10.0.2.15

The targeted port scan identified the following open ports on 10.0.2.2:

| Port | Service | Version |
|------|---------|---------|
| 80 | HTTP | Microsoft IIS 10.0 |
| 135 | MSRPC | Microsoft Windows RPC |
| 445 | Microsoft-DS | Not identified |
| 3306 | MySQL | 8.0.46 |
| 5357 | HTTP | Microsoft HTTPAPI 2.0 |

Port 53 (DNS) was also identified as open on 10.0.2.3.

The scan also reported filtered ports where responses were unavailable.

6. Potential Security Risks

- Port 80: Unencrypted HTTP communication may expose sensitive information.
- Port 135: Exposed RPC services may increase the attack surface.
- Port 445: Exposed SMB services may create file-sharing security risks.
- Port 3306: An exposed MySQL service may be targeted for unauthorized database access.
- Port 5357: Unnecessary device services may increase network exposure.
- Port 53: Improperly configured DNS services may introduce security risks.

An open port does not automatically indicate a vulnerability. Proper configuration and access control are important.

7. Conclusion

Successfully performed network host discovery and TCP SYN scanning using Nmap in Kali Linux. 
Identified active hosts, open ports and associated services. Saved scan results in TXT, XML and HTML formats.

This task helped develop basic knowledge of network reconnaissance, port scanning and network security.

## 8. Repository Contents

- screenshots/ – Screenshots of Nmap version, IP configuration, host discovery and scan results.
- scan_results.txt – Text scan output.
- scan_results.xml – XML scan output.
- scan_results.html – HTML scan report.
- README.md – Project documentation.

Disclaimer
This scan was performed on the VirtualBox NAT network for educational purposes. 
Network scanning should only be performed on systems and networks for which permission has been granted.
