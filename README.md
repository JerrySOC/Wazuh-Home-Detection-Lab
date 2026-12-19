# Wazuh-Home-Detection-Lab
<br>

## Objective 

This repository provides guide for deploying and configuring Wazuh (SIEM) to collect and monitor logs, security events, File Integrity Monitoring (FIM), and Sysmon telemetry, as well as to detect and analyze simulated brute-force attacks.

<br>

## Step 1: Deploying and Configuring Wazuh Manager
**Wazuh Manager** is the brain of the system that receives logs from agents, analyzes them using decoders and rules, and generates security alerts.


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
Download and run the Wazuh 4.14 installation assistant.<br>
Run the command: <br>
```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```
<img width="1917" height="1077" alt="wazuh install complete" src="https://github.com/user-attachments/assets/e8284073-ee24-4428-99d5-97d3eb1a335d" />

We were using an ssh connection from our Windows host with command:
```bash
ssh jerry@192.168.0.105
```

**4. Onpe Wazuh dashboard  :** <br>
Visit https://192.168.0.105 <br>
Input credentials: <br>
Username: `admin` <br>
Password: `6ZW2sNd60stwnDc46WA+?m3sakKLx84t`



<img width="1917" height="1022" alt="wazuh 1" src="https://github.com/user-attachments/assets/d512afa6-073b-4b7f-89bd-15d9c8fa0c75" /> <br>

**5. Enable archives :** <br>

1. Change the user **jerry** to **root**
2. navigate to **/var/ossec/etc** 
3. command **nano ossec.conf** to modify it





<img width="1917" height="1077" alt="enable archives 1" src="https://github.com/user-attachments/assets/421cfca8-e331-4a77-bfc1-82b6dcbb3fe6" /> <br><br>

4. change **<logall** to yes

 5.change  **<logall\_json> to yes and save**



 <img width="1917" height="1077" alt="enable archvies 2" src="https://github.com/user-attachments/assets/df7d48cc-a82b-4236-a33c-9924b2235860" /> <br><br><img width="1917" height="1077" alt="enable archives 3" src="https://github.com/user-attachments/assets/429eb169-588d-4c31-9622-273cd56480ed" />


**6. Configure the Filebeat :** <br>
**Filebeat** is a lightweight log shipper that acts as a courier between the Wazuh Manager and the Wazuh Indexer. It reads generated alerts from the Manager's log file (alerts.json) and securely sends them to the Indexer so you can search and view them in the Dashboard <br>
<br>
1.navigate to:  `cd /etc/filebeat/`

2.`nano filebeat.yml`




<img width="1917" height="1077" alt="enable archives 3" src="https://github.com/user-attachments/assets/9f3af070-4c79-4bb5-bc63-08bd08832246" /> <br><br>

3.change filebeat.modules : module archives : **true** <br>




<img width="1917" height="1077" alt="enable archvies 4" src="https://github.com/user-attachments/assets/da1a92a2-cea6-4431-af75-dc000e2eb873" /> 

**7. Create an index pattern for archives :** <br>

