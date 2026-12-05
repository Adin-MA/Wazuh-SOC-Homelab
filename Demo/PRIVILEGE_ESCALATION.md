# Privilege Escalation

## Scenario
A privileged shell execution was simulated on the monitored Ubuntu agent using `sudo` commands.

---

## Why It Matters
Privilege escalation allows an attacker to gain elevated access and execute administrative commands, making it a critical stage in many Linux attacks.

---

## Attack Method
The following commands were executed to simulate root-level activity:

```bash
sudo su
sudo sh
sudo bash
sudo -i
```

<p align="left">
 <img src="../Assets/Demo/Privilege-Escalation/Commands/Privilege-Escalation-Commands.png" width="600"/>
</p>

---

## Detection
A custom Wazuh rule monitors successful `sudo` executions and detects privileged shell activity.

| Item | Value |
|------------------|-------|
| Log Source | Journald |
| Detection Rule | Custom Privilege Escalation Rules |
| Rule IDs | 100300–100302 |
| Detection Type | Privileged Shell Execution | 
| Monitored Commands | `su`, `sh`, `bash`, `sudo -i` |
| Alert Level | 12 |

---

## Response
After a privileged shell execution was detected:

- A high-severity Wazuh alert was generated.
- Command execution details were extracted from the Journald event..
- A real-time Telegram notification was sent to the administrator.

---

## Demonstration

A short demonstration of the complete detection and automated response workflow.

### 1. Ubuntu Endpoint
<img src="../Assets/Demo/Privilege-Escalation/GIF/Ubuntu.gif" width="100%">

### 2. Wazuh Manager
<img src="../Assets/Demo/SSH-Evidence/GIF/Debian.gif" width="100%">

### 3. Telegram Alert
<img src="../Assets/Demo/SSH-Evidence/GIF/Telegram.gif" width="100%">


---

## Evidence
### 1. Wazuh Alert (`alerts.log`)
Security alerts generated after privileged shell execution.

<p align="left">
 <img src="../Assets/Demo/Privilege-Escalation/Wazuh-Alert/Wazuh-Su-Alert.png" width="1000"/>
</p>
<p align="left">
 <img src="../Assets/Demo/Privilege-Escalation/Wazuh-Alert/Wazuh-Sh-Alert.png" width="1000"/>
</p>
<p align="left">
 <img src="../Assets/Demo/Privilege-Escalation/Wazuh-Alert/Wazuh-Bash-Alert.png" width="1000"/>
</p>

### 2. Telegram Alert Notification
Telegram notification generated after privileged shell execution was detected by the custom Wazuh rule.

<p align="left">
 <img src="../Assets/Demo/Privilege-Escalation/Telegram-Alert/Telegram-Su-Alert.png" width="300"/>
 <img src="../Assets/Demo/Privilege-Escalation/Telegram-Alert/Telegram-Sh-Alert.png" width="300"/>
 <img src="../Assets/Demo/Privilege-Escalation/Telegram-Alert/Telegram-Bash-Alert.png" width="300"/>
</p>
