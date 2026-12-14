**Nmap – Network Scanning and Security Analysis**

A practical university project demonstrating the use of Nmap (Network Mapper)
for basic network discovery, TCP port scanning, service identification,
operating-system detection attempts, and saving scan output in a controlled lab
environment.



**Project Overview**

Nmap is a free, open-source network discovery and security auditing tool. It
sends network packets to a target and analyzes the responses to identify
reachable hosts, port states, and, where possible, services and version
information.

This repository documents practical work performed in a Kali Linux environment.
The screenshots show Nmap 7.99 and scans against the local loopback target
(127.0.0.1) and a lab network (10.0.2.0/24).



**Authorized-use notice:** Run scans only against systems and networks that you
own or have explicit permission to assess. The subnet shown in the screenshots
should be treated as a lab environment.



**Objectives**

* Understand Nmap's purpose and basic working principles.
* Verify an Nmap installation.
* Discover reachable hosts in an authorized lab network.
* Identify open and closed TCP ports.
* Detect service and version information where available.
* Attempt operating-system identification.
* Save and review scan output.
* Interpret findings without assuming that every open port is a vulnerability.



**Environment and Observed Findings**

Operating environment: Kali Linux terminal  
Nmap version: 7.99  
Local target: 127.0.0.1  
Lab subnet discovery: 10.0.2.0/24  
Detected service: SSH on TCP port 22  
Service/version: OpenSSH 10.3p1 Debian 4  
Host discovery result: 3 hosts reported up on the displayed /24 scan  
OS detection: Attempted; Nmap reported no OS matches

Results can vary with the target's configuration, active services, firewall
rules, and scan privileges.



**Practical Demonstrations**

The commands below reflect the practical commands visible in the supplied
screenshots. Use them only on your own machine or an authorized lab target.

**1. Verify the Nmap installation**

&#x20;   nmap --version


The screenshot shows Nmap version 7.99.

**2. Basic scan of the local machine**

&#x20;   nmap 127.0.0.1


The scan reports the local host as up. In the captured output, TCP port 22 (SSH)
is open.

**3. Service and version detection**

&#x20;   nmap -sV 127.0.0.1


The captured result identifies the service on TCP port 22 as SSH and reports
OpenSSH 10.3p1 Debian 4.

**4. TCP port 22 scan**

&#x20;   nmap -p 22 127.0.0.1


The screenshot shows TCP port 22 as open.

**5. Default script scan of port 22**

&#x20;   nmap -sC -p 22 127.0.0.1


This demonstration runs Nmap's default scripts against the selected port on the
local target.

**6. SSH banner information**

&#x20;   nmap --script=banner -p 22 127.0.0.1


The captured output displays an SSH banner identifying OpenSSH 10.3p1 Debian 4.

**7. Operating-system detection attempt**

&#x20;   sudo nmap -O 127.0.0.1


Nmap attempted OS detection, but the captured result states that no OS matches
were found. OS detection is an estimate and may not identify every target.

**8. Save scan output to a text file**

&#x20;   nmap -sV -oN scan-result.txt 127.0.0.1


The screenshot shows the output being saved to scan-result.txt and then
displayed in the terminal using:

&#x20;   cat scan-result.txt


**Understanding the Results**

Open: An application is listening for connections on that port.  
Closed: The port is reachable, but no application is listening.  
Filtered: A firewall or other network control prevents Nmap from
determining whether the port is open or closed.

An open port does not automatically mean a vulnerability. The service should be
reviewed for necessity, secure configuration, and appropriate protection.



**Conclusion**

This practical project demonstrates how Nmap can support network discovery and
basic security assessment by identifying reachable hosts, port states, and
service information. It also highlights the importance of interpreting scan
results carefully and conducting all testing with authorization.



**Author:** Rehan Arshad (BSCB-3B-141)





