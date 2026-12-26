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

## 5.5 Password Dictionary File
A password list is a text file containing multiple password entries used for authorized password security testing.

<img width="836" height="191" alt="5 cat" src="https://github.com/user-attachments/assets/a5a72a37-433f-4b39-9736-d5b3975f7e40" />

**Command:**

`nano akshupass.txt`

**Use:**

- To create a custom password list.
- To add password entries for lab testing.
- To prepare a password dictionary for Hydra.

## 5.6 Lab Files and Directory Listing
After creating the password file, it is important to verify its contents before using it in the testing process.

<img width="839" height="50" alt="6 ls" src="https://github.com/user-attachments/assets/97201c4b-bb37-4bb8-9c1c-02655218dba1" />

**Command:**

`cat akshupass.txt`

**Use:**

- To display the password list.
- To verify the file contents.
- To check the password list before testing.

## 5.7 FTP Service Result
FTP (File Transfer Protocol) is a network protocol used to transfer files between a client and a server.
Port 21 is the standard control port used by FTP.

<img width="859" height="362" alt="7 -sV -P" src="https://github.com/user-attachments/assets/b21db1b4-a599-46a1-aa4d-0015d96c47b4" />

**Command:**

`nmap -sV -p 21 <TARGET_IP>`

**Use:**

- To identify whether FTP service is running.
- To check the FTP service version.
- To confirm the target service before Hydra testing.

## 5.8 Hydra Final Testing
Hydra is used to perform authorized password testing against the FTP service using a username and a custom password list.

<img width="859" height="130" alt="8 last scanning" src="https://github.com/user-attachments/assets/ab80ee22-bbfe-418a-828b-1512466351ce" />

**Command:**

`hydra -l -P akshupass.txt ftp://<TARGET_IP> -t 4 -V`

**Command Explanation:**

- "-l" : Specifies a single username.
- "-P" : Specifies the password list file.
- "ftp://" : Specifies the FTP service.
- "-t 4" : Uses four parallel tasks.
- "-V" : Displays each login attempt.

**Use:**

- To test FTP login security.
- To identify weak passwords in the authorized lab.
- To understand how brute-force attacks work.

## 5.9 FTP Final Connection
After identifying valid login credentials during authorized testing, an FTP connection can be established to verify the login.

<img width="601" height="60" alt="9 ftp" src="https://github.com/user-attachments/assets/3d9662be-18bd-4e18-af0a-54233e32943d" />

**Command:**

`ftp <TARGET_IP>`

**Use:**

- To connect to the FTP server.
- To verify the discovered credentials.
- To understand FTP authentication.
## 5.10 Practical Findings

| Parameter | Observed Result |
|---|---|
| Target Host | 192.168.91.129 |
| Host Status | Reachable during the scan |
| FTP Port | 21/TCP |
| FTP State | Open |
| FTP Version | vsFTPd 2.3.4 |
| Hydra Result | The supplied lab output reports one valid credential match; credential values are redacted.|

## 5.11. Security Recommendations

- Use long, unique passwords and avoid commonly used or reused credentials.
- Apply login rate limiting and monitor repeated authentication failures.
- Prefer SFTP or correctly configured FTPS over unencrypted FTP.
- Restrict service access to approved users and trusted systems.
- Disable unnecessary services and keep server software updated.

## Conclusion
This practical introduced FTP authentication security assessment in a controlled virtual environment. Nmap helped identify the FTP service and its reported version, while the Hydra demonstration highlighted the risks associated with weak credentials. The exercise reinforced the importance of strong passwords, monitoring, access restrictions, and encrypted file-transfer protocols.

## Ethical Usage Statement
This report documents an educational exercise using Kali Linux and Metasploitable 2 in an isolated lab. Testing systems without explicit authorization is prohibited. Password values and login details have been redacted from the screenshots before public sharing.

## AUTHOR

Akshada Nalkar

Cyber Security Enthusiast | Aspiring SOC Analyst
