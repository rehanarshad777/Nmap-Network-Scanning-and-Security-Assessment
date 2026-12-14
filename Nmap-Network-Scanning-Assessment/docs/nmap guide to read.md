# Nmap Practical Guide

## Introduction
Nmap (Network Mapper) is an open-source network scanning and security auditing tool. It is used to discover devices on a network, identify open ports, detect services, and gather information about operating systems.

This repository provides a beginner-friendly practical guide to Nmap, including installation, commands, practical demonstrations, screenshots, and result analysis.

## Objectives
- Understand the basic concept of Nmap.
- Learn how to install and configure Nmap.
- Discover hosts on a network.
- Identify open ports and running services.
- Perform service and OS detection.
- Understand different scanning techniques.
- Analyze scan results.
- Learn the importance of Nmap in cybersecurity.

## Features
1. Host Discovery
2. Port Scanning
3. Service Version Detection
4. Operating System Detection
5. Fast Scanning
6. Default Script Scanning
7. Scan Result Saving

## Installation
Install Nmap on Kali Linux:

```bash
sudo apt update
sudo apt install nmap -y
```

Verify installation:

```bash
nmap --version
```

## Practical Tasks
| Task | Command |
|---|---|
| Version Check | `nmap --version` |
| Help Menu | `nmap -h` |
| Host Discovery | `nmap -sn 127.0.0.1` |
| Port Scan | `nmap 127.0.0.1` |
| Service Detection | `nmap -sV 127.0.0.1` |
| OS Detection | `sudo nmap -O 127.0.0.1` |
| Quick Scan | `nmap -F 127.0.0.1` |
| Default Scripts | `nmap -sC 127.0.0.1` |
| Save Results | `nmap -oN scan-results.txt 127.0.0.1` |

## Importance in Cybersecurity
Nmap helps security professionals identify exposed network services, discover devices, assess network configurations, and support security audits.

## Repository Contents
- Introduction and overview
- Installation guide
- Practical scanning tasks
- Screenshots
- Results and analysis
- Troubleshooting
- Cybersecurity applications
- References

## Safety Notice
All scanning activities in this repository must be performed on authorized systems or laboratory environments.

## Conclusion
Nmap is an important tool for network discovery and security auditing. This practical guide demonstrates its major features and provides students with hands-on experience in network scanning.

## References
- Official Nmap Website: https://nmap.org/
- Nmap Documentation: https://nmap.org/book/man.html
- Nmap Reference Guide: https://nmap.org/book/
