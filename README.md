# FTP Authentication Security Analysis Using Hydra

## 1. Introduction
 This project examines FTP authentication security using THC Hydra in a controlled cybersecurity laboratory. Kali Linux is used as the testing machine and Metasploitable 2 is used as the intentionally vulnerable target. Nmap is used to identify the FTP service and its reported version. The practical highlights the risks of weak credentials and the importance of secure authentication.

## 2. Project Objectives
- Understand FTP service identification and authentication security.
- Use Nmap to inspect the target service and port information.
- Become familiar with Hydra as an authorized authentication-testing tool.
- Observe how weak credentials can affect network services.
- Review defensive controls that help protect FTP access.

## 3. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Kali Linux | Security testing operating system |
| THC Hydra | Authentication security testing |
| Nmap | Network scanning and service detection |
| Metasploitable 2 | Intentionally vulnerable lab target |
| FTP | File Transfer Protocol |
| VMware Workstation | Virtual machine platform |

## 4. Laboratory Configuration

| Component | Details |
|---|---|
| Testing Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Testing Tool | THC Hydra |
| Network Scanning Tool | Nmap |
| Virtualization Platform | VMware Workstation |
| Target Service | FTP |
| Network Environment | Isolated Virtual Lab |

## 5.1 Target Network Information
The Metasploitable 2 terminal output shows its network interface configuration. 
The target address used in this lab is `192.168.91.129.`

<img width="490" height="242" alt="1meta-ip" src="https://github.com/user-attachments/assets/45fa2088-05a2-499e-b903-ca03642b34dd" />

**Command:**

`ifconfig`

**Use:**
- To identify the IP address of the target machine.
- To verify network configuration.
- To establish communication between Kali Linux and Metasploitable 2.

## 5.2 Kali Linux Lab Environment
Kali Linux is used as the testing machine, while Metasploitable 2 runs as the intentionally vulnerable target in VMware Workstation.

<img width="958" height="539" alt="2 kali " src="https://github.com/user-attachments/assets/99183c22-9b02-481d-9706-c98de1c775ff" />

**Tools Used:**

- Kali Linux
- Hydra
- Nmap
- VMware Workstation

**Use:**

Kali Linux is used as the attacker machine to perform authorized security testing in the lab environment

## 5.3 Hydra Tool Availability
Hydra is a password-testing tool used to check login security by performing authorized login attempts against supported network services.

<img width="860" height="215" alt="3" src="https://github.com/user-attachments/assets/67436a80-d3bd-42a7-9bd9-4fdbd5c3c623" />

**Command:**

`sudo apt update sudo apt install hydra -y`

**Verification Command:**

`hydra -h`

Use:

- To install THC Hydra in Kali Linux.
- To verify successful installation.
- To view available Hydra options.

## 5.4 Nmap Service Detection
The Nmap scan reports FTP on port 21/tcp and identifies vsFTPd 2.3.4. Other discovered services are also visible.

<img width="850" height="289" alt="4 scan -sv " src="https://github.com/user-attachments/assets/28f29e46-d09f-4a78-b373-77c28d10dde7" />

**Command:**

`nmap -sV -p 21 <TARGET_IP>`

**Use:**

- To scan FTP port 21.
- To identify the FTP service.
- To detect the service version running on the target machine.

## 5.5 FTP Server Connection
The FTP client reaches the target server and receives the greeting: 220 (vsFTPd 2.3.4).

<img width="836" height="191" alt="5 cat" src="https://github.com/user-attachments/assets/a5a72a37-433f-4b39-9736-d5b3975f7e40" />




