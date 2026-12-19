# Wazuh-Home-Detection-Lab
<br>

## Objective 

This repository provides guide for deploying and configuring Wazuh (SIEM) to collect and monitor logs, security events, File Integrity Monitoring (FIM), and Sysmon telemetry, as well as to detect and analyze simulated brute-force attacks.

<br>

## Step 1: Deploying and Configuring Wazuh Manager

1. Download iso image Ubuntu v.24.04 from https://releases.ubuntu.com/24.04
2. Download Vmware Worksation Pro 26H1 from https://broadcom.com/downloads
3. Install Vmware
4. Create a new virtual machine Ubuntu with settings:
   - Memory: 8 GB
   - Processors: 4
   - Hard Disk: 80 GB


### VmWare Workstation/ VmWare Player
**1. Change the network adapter:**

1. Open VMware, right-click your Wazuh VM, and select **Settings**.
2. Select the **Network Adapter** entry.
3. Change the network connection from **NAT** to **Bridged Adapter**.
4. Click **OK**.


<img width="1917" height="1077" alt="wazuh config" src="https://github.com/user-attachments/assets/3eac9688-65a4-4b70-975e-5f8b0cc53afd" />

<br><br>

**2. Install Ubuntu :**
<br><br>
<img width="1280" height="800" alt="Wazuh server-2026-12-10-01-05-31" src="https://github.com/user-attachments/assets/a1ac5bdf-aa0e-4320-b3b5-b64a28df1b77" />

**3. Install Wazuh :** <br>
Download and run the Wazuh installation assistant.<br>
Run the command: <br>
```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```
<img width="1917" height="1077" alt="wazuh install complete" src="https://github.com/user-attachments/assets/e8284073-ee24-4428-99d5-97d3eb1a335d" />




