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
<br><br>


**7. Create an index pattern for archives :** <br>
 1.Navigate to Dashboards management /index patterns/ Create index pattern <br>
 2. Input index pattern name: `wazuh-archives*` <br>
 3. Select primary time field - `Timestamp` <br>
 4. Click **Create index pattern** <br>
 5. Now you should see wazuh-archives* and see some events finally <br><br><br>
 
 <img width="1915" height="1027" alt="index pattern 2" src="https://github.com/user-attachments/assets/553236f3-526a-4860-9a72-ac658c1f889d" />
<br><br><br>




<img width="1917" height="1026" alt="index pattern 3" src="https://github.com/user-attachments/assets/27d856f7-07e1-4003-8da8-1f000ed656e0" />


## Step 2: Installing Wazuh agent on Windows 10
1. Download Windows 10.iso
2. Install Windows 10 Virtual machine in VmWare.
3. Connect to Windows 10 VM via RDP from your host.
   






<img width="1917" height="1077" alt="RDP WIN10" src="https://github.com/user-attachments/assets/98ef93dd-f22c-47e7-a476-4e293f72bd0b" /> <br><br>

 
4.Open Wazuh dashboard -> Deploy new agent <br>
5.Select Windows MSI 32/64 bits <br>
6.Under the server address we want to put our wazuh server : 192.168.0.105 <br>
7.Assign an agent name: jerry-windows <br>



<br>
<img width="1917" height="1027" alt="win agent 1" src="https://github.com/user-attachments/assets/aabdaa4e-90d0-481a-97a7-e164111d09a7" />
<br><br>
8.Run the following command to download and install the agent: <br>

```bash
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi -OutFile $env:tmp\\wazuh-agent; msiexec.exe /i $env:tmp\\wazuh-agent /q WAZUH\_MANAGER='192.168.0.105' WAZUH\_AGENT\_NAME='jerry-windows' 
```
<br><br>

Start the agent: 
```bash
NET START Wazuh
```


Wazuh service is starting.

You can see a new agent in Wazuh dashboard.


 <img width="1510" height="842" alt="WIN10 install agent" src="https://github.com/user-attachments/assets/72cfe6d3-e310-4f0e-a72d-99dfd38c5abf" />

 <br><br>

Start the agent: 
```bash
NET START Wazuh
```


Wazuh service is starting.

You can see a new agent in Wazuh dashboard.


## Step 3: Installing Wazuh agent on Linux 
1.Deploy new agent.

2.Select Linux DEB amd64

3.Server address remains the same.

4.Agent name: jerry-linux

5.Connect to Ubunut via ssh.

6.Run the following command to download and install the agent:

```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent\_4.14.11-1\_amd64.deb \&\& sudo WAZUH\_MANAGER='192.168.0.105' WAZUH\_AGENT\_NAME='jerry-linux' dpkg -i ./wazuh-agent\_4.14.11-1\_amd64.deb
```


7.Open powershell as administrator and copy the command.

Start the agent:
```bash
sudo systemctl daemon-reload
```
<br>

```bash
sudo systemctl enable wazuh-agent
```
<br>

```bash
sudo systemctl start wazuh-agent
```
<br>

<img width="1917" height="1025" alt="wazuh dashboard agent 2" src="https://github.com/user-attachments/assets/0e62e18f-db00-401d-8559-972b319cc77c" />

