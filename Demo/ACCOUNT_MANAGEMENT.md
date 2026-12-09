# Account Management

## Scenario

Account management activities were simulated on the monitored Ubuntu endpoint to test the detection of user and group modifications.

---

## Why It Matters

Unauthorized account and group modifications can introduce new access paths, alter existing permissions, or grant additional privileges to users. Monitoring these activities helps identify suspicious changes to the system's identity and access management.

---

## Attack Method

The following commands were executed on the monitored Ubuntu endpoint to simulate account and group management activities:

```bash

sudo useradd bob
sudo userdel anita
sudo groupadd dev
sudo groupdel dev
sudo usermod -aG sudo bob

```

<p align="left">
 <img src="../Assets/Demo/Account-Management/Commands/Account-Management-Commands.png" width="600"/>
</p>

---

## Detection

Custom Wazuh rules monitor Linux account and group management activities through Auditd events normalized by the custom Auditd Event Normalizer.

| Item | Value |
|------------------|-------|
| Log Source | Auditd (Normalized Events) |
| Detection Rule | Custom Account Management Rules |
| Rule IDs | 100400–100405 |
| Detection Type | Account and Group Management |
| Monitored Commands | useradd, userdel, groupadd, groupdel, usermod -aG sudo |
| Alert Level | 11 |

---

## Response

After an account management activity was detected:

- A Wazuh security alert was generated.
- Relevant account or group modification details were extracted from the normalized Auditd event.
- A real-time Telegram notification was sent to the administrator.

---

## Demonstration

The following demonstration shows the account management detection workflow, from account and group modifications on the Ubuntu endpoint to alert generation by the Wazuh Manager and Telegram notification.

### 1. Ubuntu Endpoint

<img src="../Assets/Demo/Account-Management/GIF/Ubuntu.gif" width="100%">

### 2. Wazuh Manager

<img src="../Assets/Demo/Account-Management/GIF/Debian.gif" width="100%">

### 3. Telegram Alert

<img src="../Assets/Demo/Account-Management/GIF/Telegram.gif" width="100%">

---

## Evidence

### 1. Wazuh Alerts (`alerts.log`)

The following alerts demonstrate the detection of account and group management activities by the custom Wazuh rules.

<p align="left">
 <img src="../Assets/Demo/Account-Management/Wazuh-Alert/User-Creation.png" width="1000"/>
</p>

<p align="left">
 <img src="../Assets/Demo/Account-Management/Wazuh-Alert/User-Deletion.png" width="1000"/>
</p>

<p align="left">
 <img src="../Assets/Demo/Account-Management/Wazuh-Alert/Group-Creation.png" width="1000"/>
</p>

<p align="left">
 <img src="../Assets/Demo/Account-Management/Wazuh-Alert/Group-Deletion.png" width="1000"/>
</p>

<p align="left">
 <img src="../Assets/Demo/Account-Management/Wazuh-Alert/Group-Membership-Modification.png" width="1000"/>
</p>

<p align="left">
 <img src="../Assets/Demo/Account-Management/Wazuh-Alert/Group-Membership-Modification1.png" width="1000"/>
</p>

<p align="left">
 <img src="../Assets/Demo/Account-Management/Wazuh-Alert/Group-Membership-Modification2.png" width="1000"/>
</p>

### 2. Telegram Alert Notifications

Telegram notifications generated after the custom Wazuh rules detected account and group management activities.

<p align="left">
 <img src="../Assets/Demo/Account-Management/Telegram-Alert/User-Creation.png" width="300" height="500"/>
 <img src="../Assets/Demo/Account-Management/Telegram-Alert/User-Deletion.png" width="300" height="500"/>
 <img src="../Assets/Demo/Account-Management/Telegram-Alert/Group-Creation.png" width="300" height="500"/>
 <img src="../Assets/Demo/Account-Management/Telegram-Alert/Group-Deletion.png" width="300" height="500"/>
 <img src="../Assets/Demo/Account-Management/Telegram-Alert/Group-Membership-Modification.png" width="300" height="500"/>
</p>
