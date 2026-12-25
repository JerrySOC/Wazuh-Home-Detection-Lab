# Wazuh Home Detection Lab
<br>



## Objective & Architecture

This repository documents a home SOC detection lab built with **Wazuh (SIEM)** to practice end-to-end log collection, endpoint telemetry, alert triage, and incident investigation. It covers deploying Windows and Linux agents, configuring **Sysmon** and **File Integrity Monitoring (FIM)**, simulating common attack techniques (account manipulation, SSH failures, RDP brute force), and building custom monitoring dashboards.

### Lab Environment Overview

| Role | Operating System | IP Address | Key Services / Purpose |
| :--- | :--- | :--- | :--- |
| **Wazuh Manager (SIEM)** | Ubuntu Server 24.04 | `192.168.0.105` | Log ingestion, rule engine, Wazuh Indexer & Dashboard |
| **Windows Endpoint** | Windows 10 | `192.168.0.109` | Wazuh agent (`jerry-windows`), Sysmon, FIM, RDP target |
| **Linux Endpoint** | Ubuntu | `192.168.0.107` | Wazuh agent (`jerry-linux`), Sysmon for Linux, SSH target |
| **Attacker / Host** | Host OS / Kali / Ubuntu | `192.168.0.107` | Running Nmap, Hydra, and SSH/RDP simulation tests |

> **Note on Credentials:** All passwords and lab-specific credentials shown in this documentation have been redacted or represent temporary, isolated virtual machine accounts created strictly for testing purposes.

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

**4. Open Wazuh dashboard  :** <br>
Visit https://192.168.0.105 <br>
Input credentials: <br>
Username: `admin` <br>
Password: `admin12345678910`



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
**Filebeat** is a lightweight log shipper that acts as a courier between the Wazuh Manager and the Wazuh Indexer. It reads generated alerts from the Manager's log file (alerts.json) and securely sends them to the Indexer , so you can search and view them in the Dashboard <br>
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
6.Under the server address , we want to put our wazuh server : 192.168.0.105 <br>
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

## Step 4: Installing Windows Sysmon

**System Monitor** (Sysmon) by Microsoft Sysinternals provides this advanced telemetry. We will install Sysmon with a community configuration and forward its logs to Wazuh

1.Go to https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon

2.Download sysmon v15.3
 
3.Go to https://github.com/olafhartong/sysmon-modular
<br><br>
<img width="1735" height="1015" alt="sysmon config" src="https://github.com/user-attachments/assets/65351a04-df9c-444f-9ac9-b6ec6eabc800" />

<br>


4.Download sysmonconfig.xml

5.Extract folder Sysmon and move sysmonconfig.xml to this folder Sysmon.

6.open powershell and input command:

cd C:\\Users\\banan\\Downloads\\Sysmon 
.\\Sysmon.exe -i .\\sysmonconfig.xml

7.It is going to instruct to install Sysmon using this config file
<br><br>

<img width="1532" height="885" alt="sysmon complete" src="https://github.com/user-attachments/assets/f9f9553a-f41d-4381-97a9-b861cba7f98e" />
<br>

8.Open services and check , if sysmon is installed. <br><br>

<img width="1532" height="881" alt="checking sysmon if install" src="https://github.com/user-attachments/assets/33d48ff5-53c4-46a0-a1da-e1bfaf79ae91" />

<br>

You dont see any events sourcing from Sysmon yet. <br>
We need to configure Wazuh settings to instruct the agent to push Sysmon data.<br>

Open notepad and Open file **ossec.conf** which is located C:\Program Files (x86)\ossec-agent<br>
If you dont see it, select All files in the right corner.


This is a configuration of our agent.<br>
We cannot see anything related with Sysmon.<br>
Scroll down and find this setting :<br>


<img width="1542" height="930" alt="changing sysmon v notepade" src="https://github.com/user-attachments/assets/9b0d9f06-fcba-455e-a452-ae712f9a8f45" />
<br><br>

```xml
<!-- Log analysis -->
<localfile>
  <location>Application</location>
  <log_format>eventchannel</log_format>
</localfile>
```
<br>

Now you have to find the path to Sysmon in order to modify it.<br>
Open Event Viewer.<br>
Open Applications and services logs/Microsoft-Windows-Sysmon/Operational<br>
Click on properties and copy Full Path: Microsoft-Windows-Sysmon/Operational<br>






<img width="1542" height="930" alt="sysmon path v event vieweri" src="https://github.com/user-attachments/assets/765e2e44-0682-4dbf-832a-563f3baf7138" />
<br><br>
Modify it to this final version:


```xml
<!-- Log analysis -->
<localfile>
  <location> Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Click save and restart Wazuh agent.<br>
This confirms , that Sysmon data is now flowing into your Wazuh dashboard from your Windows Virutal Machine.



### Generating a Sysmon Alert

To simulate suspicious file-drop activity, an executable file named `payload.exe` was placed in `C:\Users\banan\AppData\Local\Temp\`, a directory frequently abused by malware to stage payloads.

**Triggered Wazuh Alert:** `Executable file dropped in folder commonly used by malware`

* **Primary Telemetry Source:** Sysmon (typically **Event ID 11 – FileCreate**) or Wazuh's File Integrity Monitoring (FIM) detects the creation of the executable inside a high-risk user directory.
* **Supporting Windows Context (Event ID 4656):** *A handle to an object was requested.* When auditing is enabled, this event provides supporting visibility showing which user or process requested access to the file, folder, or registry key—useful during triage to confirm the actor behind the file interaction.





<br>
<img width="1497" height="812" alt="payload exe" src="https://github.com/user-attachments/assets/5a90d3fc-677c-4abd-b9d7-edf020697457" />
<br>




<img width="1917" height="1027" alt="wazuh payload" src="https://github.com/user-attachments/assets/228502fa-273c-4047-808e-5597f4a4add4" />

<br><br>

## Step 5: Installing Linux Sysmon

Go to https://github.com/microsoft/Sysmon-Linux/blob/main/INSTALL.md <br>
Copy this commands: 

```bash
wget -q https://packages.microsoft.com/config/ubuntu/$(lsb_release -rs)/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
```
<br>

```bash
sudo apt-get update 
```

```bash
sudo apt-get install sysmonforlinux 
```

Download a Linux sysmon configuration file <br>

```bash
wget https://raw.githubusercontent.com/microsoft/MSTIC-Sysmon/refs/heads/main/linux/configs/collect-all.xml
```

Install the sysmon using command:

```bash
sudo sysmon -i collect-all.xml
```

Sysmon logs are going to be located in /var/log directory  under the Syslog

## Step 6: Simulating Suspicious Activity to Test Endpoint Telemetry

The objective here is to simulate basic post-exploitation/discovery commands (e.g., net user, net localgroup) on the endpoint to verify that Sysmon and Wazuh properly capture and alert on potential system breach activity.

You can open cmd and write some commands:

```xml
net user - lists all users
net localgroup - lists group
net localgroup Administrators - lists all administrators
net user guest /active:yes - turn on user guest
net user guest Heslo123 - change password of guest to Heslo123
net user student1 Heslo1234 /add -   add new user with password 
net localgroup administrators student1 /add  - add student1 to Administrators
```
<img width="1532" height="897" alt="cmd prikazy vo Windowse telemetry" src="https://github.com/user-attachments/assets/828dcbe5-668e-4c5b-842c-6c499a3ee37b" />

<br><br>
Now we are going to check Wazuh dashboard , if these events have shown up.<br>

## EventID: 4726 <br>
There is a log, that shows us proof of deleting user account.<br>

A user account was deleted.<br>

```xml
Subject:
	Security ID:		S-1-5-21-3446442897-2796863146-1055620432-1001
	Account Name:		banan
	Account Domain:		DESKTOP-VC93UCH
	Logon ID:		0x108A70

Target Account:
	Security ID:		S-1-5-21-3446442897-2796863146-1055620432-1002
	Account Name:		student1
	Account Domain:		DESKTOP-VC93UCH
```

To summarize this, account banan under computer VC93UCH deleted the account student1 under computer VC93UCH


<img width="1917" height="1027" alt="4726 - user account was deleted" src="https://github.com/user-attachments/assets/a5432390-f4a4-4ffd-87ec-0a3d1b797b89" />
<br>

## EventID: 4720 <br>
Next we want to search if the user was created. We write a query:<br>

```xml
data.win.system.eventID:4720
```

"A user account was created."

```xml
Subject:
	Security ID:		S-1-5-21-3446442897-2796863146-1055620432-1001
	Account Name:		banan
	Account Domain:		DESKTOP-VC93UCH
	Logon ID:		0x108A70

New Account:
	Security ID:		S-1-5-21-3446442897-2796863146-1055620432-1002
	Account Name:		student1
	Account Domain:		DESKTOP-VC93UCH
Attributes:
Primary Group ID:	513
	Allowed To Delegate To:	-
	Old UAC Value:		0x0
	New UAC Value:		0x15
	User Account Control:	
		Account Disabled
		'Password Not Required' - Enabled
		'Normal Account' - Enabled
```

We can see group id 513 (Domain Users. For local accounts this RID means Users) – for domain and local users

Let's examine these attributes in detail:
<br>

`Normal Account` - Enabled  - a new standard user account was created<br>
`Account Disabled` - The account was created in a disabled state (common for staging by admins, or by attackers preparing a dormant persistence account).<br>
`Password Not Required` - Enabled  - High-risk flag. It bypasses password policy requirements and may allow an empty password if enabled by local policy <br>
Our goal must be to determine if this is a potential compromised device or false positive. <br>

<img width="1917" height="1027" alt="query 4720" src="https://github.com/user-attachments/assets/54714937-d9d7-43a7-80ac-461853edfd47" />


<br>


<br>
Key Fields to Check:

`SubjectUserName` / `SubjectDomainName` (who created it)

`TargetUserName` (the newly created account)

`Timestamp & agent.name` (host where it occurred and when it happened)

Next step would be verify follow-up Indicators of Compromise:
<br><br>
**4722** (Account Enabled) – was it activated shortly after?

**4738** (Account Changed) – were flags or passwords modified?

**4728** / **4732** / **4756** – was it added to privileged groups (e.g., Administrators, Domain Admins, RDP)?

**4624** / **4625** – any subsequent logon attempts using the new account?

If we confirm , that this is an unauthorized creation , we will treat it as potential persistence attempt and we have to keep the account disabled
Then investigate the creator account and how he got access to the system.


## EventID: 4624 <br> 
Successful Logon

Security Event ID 4624 is essential for any SOC analyst. Reviewing logon events daily allows you to spot anomalies, track how users and services authenticate, and quickly distinguish between legitimate OS activity (like SYSTEM / Logon Type 5) and potential threats like unauthorized RDP (Type 10) or network logons (Type 3).

```xml

"An account was successfully logged on.

Subject:
	Security ID:		S-1-5-18
	Account Name:		DESKTOP-VC93UCH$
	Account Domain:		WORKGROUP
	Logon ID:		0x3E7

Logon Information:
	Logon Type:		2
	Restricted Admin Mode:	-
	Virtual Account:		No
	Elevated Token:		No

Impersonation Level:		Impersonation

New Logon:
	Security ID:		S-1-5-21-3446442897-2796863146-1055620432-1001
	Account Name:		banan
	Account Domain:		DESKTOP-VC93UCH
	Logon ID:		0x3F8C25
	Linked Logon ID:		0x3F8BEF
	Network Account Name:	-
	Network Account Domain:	-
	Logon GUID:		{00000000-0000-0000-0000-000000000000}

```

<br> 

In this case we have a Logon type 2 , which is interactive (logon on keyboard and screen of system).

<br> <br> 
<img width="1917" height="1027" alt="4624 wazuh " src="https://github.com/user-attachments/assets/b01de2a1-5b81-4720-93e4-1f609d287284" />


## EventID: 4732 <br>


Event ID 4732 (Member added to a security-enabled local group) is critical to monitor because it directly indicates potential privilege escalation or persistence. 
Adding an account to high-privilege local groups such as Administrators or Remote Desktop Users can grant full host control or remote access

```xml

"A member was added to a security-enabled local group.

Subject:
	Security ID:		S-1-5-21-3446442897-2796863146-1055620432-1001
	Account Name:		banan
	Account Domain:		DESKTOP-VC93UCH
	Logon ID:		0x108A70

Member:
	Security ID:		S-1-5-21-3446442897-2796863146-1055620432-1002
	Account Name:		-

Group:
	Security ID:		S-1-5-32-545
	Group Name:		Administrators
	Group Domain:		Builtin


```

<img width="1917" height="1032" alt="4732 wazuh" src="https://github.com/user-attachments/assets/52fad959-310d-463e-8d2d-ceace6289054" />


## UBUNTU SSH <br>

1.Try connect via ssh , but with invalid user `suspiciousaccount` <br>
2.Open PowerShell. <br>
Type: `ssh suspiciousaccount@192.168.0.107`
<br>
3.We get output: Permission denied. <br>
4.After 3 attempts = connection reset <br>

<img width="1024" height="768" alt="suspiciousaccount ssh" src="https://github.com/user-attachments/assets/5d3f38e0-f4e4-4c5d-9f1a-dd2d777d389b" />


5.Take a look into Wazuh.  <br>
6.We type `suspiciousaccount` in searchbar. <br>
7.Extend the first log and take a look at full log: <br>

```xml
full_log
Dec 17 23:49:50 ybuntu sshd[2460]: Failed password for invalid user suspiciousaccount from 192.168.0.109 port 50363 ssh2

it shows us a failed password. Someone trying to connect to our account.


full_log
Dec 17 23:50:21 ybuntu sshd[2460]: Connection reset by invalid user suspiciousaccount 192.168.0.109 port 50363 [preauth]
It tells us that after the 3 attempts -> connection reset 

Successful login:
We enter the query-> jerry AND accepted 
full_log
Dec 17 23:58:13 ybuntu sshd[3861]: Accepted password for jerry from 192.168.0.109 port 50888 ssh2

```


<img width="1917" height="1030" alt="suspiciousaccount wazuh" src="https://github.com/user-attachments/assets/c7bed82a-2d5a-441f-b774-909cec77ae96" />
<img width="1917" height="1030" alt="jerry accepted password wazuh" src="https://github.com/user-attachments/assets/2a419ccf-a378-4ed3-bfe3-45af091f43f5" />



## Step 7: Creating a dashboard
We are going to create 2 panels:<br>
1.Metric <br>
2.Line chart 

### 1.Metric 
This is failed Windows Logon <br>
1.Creating new dashboard. <br>
2.Select a "create new dashboard". <br>
3.Next select Metric and source: wazuh-archives* <br>

4.Enter the query: `data.win.system.eventID:4625` 
<br>

We have 3 count of this eventID <br>
5.save this. <br>

### 2.Line Chart 
We want to create an chart with these EventID , how they happened in specific timeframe <br>
1.Add new panel->Visualization->Line chart <br>
2.Enter the query: `data.win.system.eventID:("4720"OR"4722"OR"4723"OR"4724"OR"4725"OR"4726"OR"4732"OR"4733"OR"4738")`

This is our final dashboard: 

<img width="1916" height="892" alt="dashboard" src="https://github.com/user-attachments/assets/4e6002d8-a57a-4bab-9827-0ad35965a2d4" />


## Step 8: File Integrity Monitoring 

1.Create folder "MyCompany" and File "Payroll" inside this folder <br>
2.We need to configure File integrity monitoring <br>
3.Open notepad as an Administrator and open configuration file `ossec.conf` <br>
4.Find the config : 
`<directories realtime="yes">%PROGRAMDATA%\Microsoft\Windows\Start Menu\Programs\Startup</directories>`
<br>
It means it detects, when files inside this specific directory are being change.
<br>
So we can add our new directory path:
`<directories realtime="yes">C:\MyCompany</directories>`
<br>
5.Restart Wazuh service to update changes. <br>
6.To demonstrate generate alert in Wazuh.
We modify file "Payroll" and save it.

<img width="1671" height="976" alt="file integrity montior win10 ossec" src="https://github.com/user-attachments/assets/8bc0963e-1527-4e96-8f81-8e1d56c4eac5" />
<br><br>

Lets get to our Wazuh to Windows 10. <br>
Select File integrity monitoring tab and there is an Event indicating , someone modify this file or deleted it.

<br>
<img width="1917" height="1026" alt="file integrity montior win10 wazuh deleted" src="https://github.com/user-attachments/assets/5eae591e-aa72-44b2-95b2-38de9081d977" />

## Step 9: RDP Brute force attack

An RDP brute force  attack is an automated cyberattack that tries large numbers of username/password combinations against a Remote Desktop Protocol (RDP) service (typically TCP port 3389) until it guesses valid credentials.

We want to simulate real brute force attack: 
1. Use nmap for scanning open ports
2. Use command: `sudo nmap -sS -T4 -n --open --min-rate 3000 -p- 192.168.0.109`

```xml
-sS	TCP SYN (half-open) scan – sends SYN, checks for SYN-ACK, then resets. Fast and stealthier; requires root.
-T4	Aggressive timing – shorter timeouts for faster scans while staying reasonably reliable.
-n	No DNS resolution – skips reverse DNS lookups to save time.
--open	Open ports only – hides closed and filtered ports from the output.
--min-rate 3000	Minimum packet rate – tries to send at least 3,000 packets/sec (may drop accuracy on slow links or firewalls).
-p-	All ports – scans the full TCP range (1–65535) instead of the default top 1,000.

```
We can see , that port 3389 is open   

<img width="1477" height="755" alt="ubuntu RDP" src="https://github.com/user-attachments/assets/79bc6d5e-59d9-46a7-b12b-19d2c20b9f00" />

3.We are going to use **Hydra.** <br>
**Hydra** is a fast, open-source network logon cracker used in cybersecurity to perform online brute-force and dictionary attacks against authentication services.
<br>
It works by rapidly sending username and password combinations from wordlists to a target login service (such as SSH, FTP, HTTP forms, SMB, MySQL, or RDP) until it finds valid credentials.
<br>
4. Use command `hydra -L usernames.txt -P wordlist.txt -t 4 rdp://192.168.0.109` <br>
5.Our attack was successful  <br>
6. We obtain credentials: username=**banan** ; password=**Heslo123** <br>
7. Next step would be use this credential via RDP to gain unauthorized access.

<img width="1477" height="756" alt="image" src="https://github.com/user-attachments/assets/493c82ec-d7a0-446d-9735-6477c6bc40cf" />

<br><br>

In Wazuh We can see a many failed  login attempts with EventID: 4625



<br><br>
<img width="1915" height="1031" alt="wazuh rdp brute force" src="https://github.com/user-attachments/assets/684fc484-c42f-42c4-b9ae-e308a7b1b62a" />


<img width="1917" height="1026" alt="image" src="https://github.com/user-attachments/assets/a0661752-a35b-4b7d-8984-9f068a6b4b98" />
<br><br>

We create a table with sourceIP, DestinationIP and LogonType to demonstrate , these are actually brute force attack.<br> <br>
### Lab Observation: Logon Type 3 vs. Logon Type 10 (RDP Brute Force)

During the Hydra RDP brute-force test, failed authentication attempts (**Event ID 4625**) appeared in Wazuh with **Logon Type 3 (Network)** rather than **Logon Type 10 (RemoteInteractive)**.

* **Why this happened in the lab:** Because **Network Level Authentication (NLA)** is enabled on the target Windows host, Hydra attempts to authenticate over the network before a full interactive RDP session is established. These pre-session authentication failures are commonly logged as **Logon Type 3**.
* **What to look for during triage:** A high volume of `4625` events with Logon Type 3 (or 10) from a single source IP indicates automated password guessing. To confirm whether the attacker succeeded, correlate those failures with a subsequent **Event ID 4624 (Successful Logon)**—where a full interactive RDP login typically appears as **Logon Type 10**.


