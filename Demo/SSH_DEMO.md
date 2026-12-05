# SSH Brute Force Attack Detection

## Scenario
A brute force attack was simulated using Kali Linux targeting the Ubuntu Server via SSH service.

---

## Why It Matters
SSH brute-force attacks are one of the most common techniques used to gain unauthorized access to Linux systems by repeatedly guessing user credentials.

---

## Attack Method
- Repeated SSH login attempts using invalid credentials
- Automated login attempts from attacker machine (Kali Linux)

<p align="left"> 
 <img src="../Assets/Demo/SSH-Evidence/Attack-Method/SSH-Bruteforce-Attempts.png" width="600"/>
</p>

---
## Detection
Wazuh detected multiple authentication failures based on predefined rules for SSH brute-force behavior.

| Item | Value |
|------|-------|
| Log Source | `/var/log/auth.log` |
| Detection Rule | Built-in SSH Authentication Rules |
| Rule IDs | 100100–100102 |
| Detection Type | Threshold-based |
| Alert Level | 13–15 |
| Active Response | Enabled |

---

## Response
After the configured detection threshold was exceeded:

- A Wazuh security alert was generated.
- Active Response automatically blocked the attacker's IP address.
- The malicious IP was added to the firewall (`iptables`).
- A real-time Telegram notification was sent.

---

## Demonstration

A short demonstration of the complete detection and automated response workflow.

<table>
  <tr>
    <td align="center">
      <b>Windows Host</b><br>
      <img src="../Assets/Demo/SSH-Evidence/GIF/Terminal.gif" width="100%">
    </td>
    <td align="center">
      <b>Wazuh Manager</b><br>
      <img src="../Assets/Demo/SSH-Evidence/GIF/Debian.gif" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center">
      <b>Telegram Alert</b><br>
      <img src="../Assets/Demo/SSH-Evidence/GIF/Telegram.gif" width="100%">
    </td>
    <td align="center">
      <b>Ubuntu Firewall</b><br>
      <img src="../Assets/Demo/SSH-Evidence/GIF/Ubuntu.gif" width="100%">
    </td>
  </tr>
</table>

---

## Evidence
### 1. Wazuh Alert (`alerts.log`)
Security alert generated after multiple failed SSH authentication attempts.

<p align="left"> 
 <img src="../Assets/Demo/SSH-Evidence/Wazuh-Alert/Wazuh-Alert-Logs.png" width="900"/>
</p>

### 2. Authentication failure events
Failed authentication attempts observed on the Ubuntu endpoint.

<p align="left"> 
 <img src="../Assets/Demo/SSH-Evidence/Authentication/Authentication-Failure-Event.png" width="900"/>
</p>

### 3. Blocked IP from Active Response logs
Attacker IP automatically blocked after the configured threshold was exceeded.

<p align="left"> 
 <img src="../Assets/Demo/SSH-Evidence/Active-Response/IP-Blocked-By-Agent.png" width="600"/>
</p>

### 4. Telegram Alert Notification
Telegram notification generated after SSH brute-force detection and Active Response execution.

<p align="left"> 
 <img src="../Assets/Demo/SSH-Evidence/Telegram-Alert/Telegram-Notif-SSH.png" width="600"/>
</p>
