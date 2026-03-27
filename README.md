# 🔐 Build a SIEM Home Lab | WAZUH File Integrity Monitoring

## 🎯 Objective
This project is to design, deploy and demonstrate a SIEM lab environment using WAZUH with a virtual Ubuntu and Windows machine connected on an internal network. This lab allows the simulation, collection, and analysis of security events in a controlled environment.
Key Goals:
- **Incident Response Simulation** – Prepare for real-world security operations by analyzing logs, generating alerts, and understanding how events are correlated.
- **Network Segmentation Practice** – Implement an internal network for local traffic between VMs while maintaining internet connectivity via NAT.
- **Security Monitoring** – Use Wazuh to detect potential security threats, unusual activity, and policy violations.
- **Log Collection and Analysis** – Capture Windows event logs on the client machine and forward them to the Wazuh server for centralized analysis.

## 🛠️ Tools & Technologies
- VirtualBox
- WAZUH agent /manager
- Ubuntu 24.04+
- Windows 11 x64

## 🧱 Lab Setup
The lab environment consists of:
- **Number of virtual machines:** 2
- **OS used:** Ubuntu | Windows
- **Network setup:**
<img width="718" height="462" alt="image" src="https://github.com/user-attachments/assets/ff3a6796-abb5-4fb1-8546-bde301e51828" />

*With this setup both VM's can access the internet via NAT and can communicate with eachother via the internal network, whilst being isolated from the host machine.*

When creating the architecture of each machine, we must consider the strain this lab will put on the machines as this was a persistant issue I found myself running into. These errors will be discussed further into the lab. To ensure smooth operation, we set up both VM's with at least 4GB of RAM as well as 50GB of hard drive space to run the Wazuh software, and 2 CPU cores for optimal performance.

## ⚙️ Methodology
Step-by-step breakdown:
# Setting Up WAZAH On Ubuntu
1. First we must ensure that the virtual machines are functioning as intended and are isolated from the host whilst remaining reachable to eachother. Opening both terminals of the VM's and listing the IP addresses should show both our NAT and Internal network adapters. We will focus on using the VM's internal addresses for further communication which have the network ID **10.38.1**. Using the "ping" command, we can see both machines can see eachother on the internal network we created, but cannot "ping" the host machine. This means we can continue to the next phase.
![VM can ping eachother](https://github.com/user-attachments/assets/98298732-111f-433d-b020-8543a732232c)
   *Both machines are able to use the host machines network whilst remaining isolated together.*
   
2. Focussing our attention to the Ubuntu machine now, as this is a fresh install of the operating system, there is no guarentee that all packages are available. To fix this we will run the **apt-get update && apt-get upgrade** command as a root user.
3. In this step, we will download the installation instance and configuration file running the following commands:
   **curl -sO https://packages.wazuh.com/4.12/wazuh-install.sh** and then **curl -sO https://packages.wazuh.com/4.12/config.yml**
4. Now we have the config.yml file, we need to edit it to reflect the details we have in our server. Run the command **nano config.yml** to edit the configuration files names and IP addresses to match our own, which is the IP **10.38.1.117**.
   <img src=https://github.com/user-attachments/assets/d54774ab-32dc-4e6c-88dc-3ef202d21e16 />
   *Ensure the IP addresses for each node matches that of our Ubuntu machines internal address.*
   
5. Now, we are ready to proceed with the installation of the Wazuh indexer, manager, filebeat, and dashboard componentsby running **bash wazuh-install.sh -a** which will install and configure all Wazuh components.
   ![login info](https://github.com/user-attachments/assets/d19d80e5-36ba-4ebd-93e1-730c6dd6129b)
    *Login credentials will be generated at the end of the process that we will make a note of.*
6. we will use the login credentials to access the Wazuh dashboard by going to Firefox browser and putting our IP address into the search engine, mine being **https://10.38.1.117.** It will prompt you to a security concern    that we can bypass by going through advanced options, and proceed to site.
   ![login to wazuh](https://github.com/user-attachments/assets/3f8f547c-1b9f-498c-980e-2367328759b2)
     *Credentials can be saved to the browser after first login.*
   
   ![wazuh homepage](https://github.com/user-attachments/assets/c54bc2a4-f391-4c26-bb94-c80e7ca73d6d)
     *The Wazuh dahsboard will appear like this prompting the user to add an agent.*
# Setting Up WAZAH Agent On Windows Machine
7. Now that our ubuntu manager machine is set up and ready to recieve data, we can now set up the windows agent machine. We add a new agent in the dashboard, and input the relevant details relating to our windows machine.     Assign a server address being our Ubuntu machines IP: **10.38.1.117**, and assign an agent name: **Windows11-Agent**.
   ![adding an agent through wazuh manager](https://github.com/user-attachments/assets/ba047361-ef55-465d-824b-29e75fc9eb3f)
    *A Powershell command will be generated for the windows agent machine.*

8. Next input the generated command into a Powershell terminal on the windows machine and wait for the agent to install on the system.
    ![install windows agent on windows VM](https://github.com/user-attachments/assets/d3213523-de36-4293-9c65-54daab5dda46)

9. After the install on the windows machine is complete, the Wazuh service will not start automatically and will have to be started manually. Navigating to services and searching for wazuh, we enter the service and select     start, beginning the connection to the Ubuntu manager.
    ![start wazuh service through services](https://github.com/user-attachments/assets/99cf0790-48cb-4fc5-a9c8-527a3916b22f)
    *The connection will take a few minutes to register with the wazuh manager on the Ubuntu machine.*

10. Returning to the Ubuntu Wazuh manager, we now see a populated dashboard with a single active agent with the name **Windows11-Agent** present. This will be where all event logs for this lab will be found and documented.
    ![Active agent](https://github.com/user-attachments/assets/dc4d2a2c-5691-45da-bf81-31eac044762b)

## 🔍 Results / Uses
### File Integrity Monitoring
A security feature in the Wazuh manager watches important files and folders on the connected agents, and alerts us when there has been a change. This helps detect unauthorised modifications, tampering, or potential malware activity. By default, most inmportant files are monitored, but specific files can be selected to be scanned and monitored by th user. This is done using a module called syscheck and is configured through the **ossec.conf** file.
![adding new directory to monitor in windows agent](https://github.com/user-attachments/assets/8c901940-6982-45e4-ade2-bc3e60a04452)
*We add the file path within the directories using the correct formatting. The Wazuh agent will scan those paths.*

The agent calculates cryptographic hashes of files and when it detects any changes from the last known state, it will send alerts to the Wazuh manager. We can see this working by making a change to that directory ourselves, for example making a text file in the directory.
![Testing new directory](https://github.com/user-attachments/assets/7cf7f15c-a3cb-4371-acf5-43492a1a364b)
![directory change flagged](https://github.com/user-attachments/assets/437bdd18-e496-45a3-bb84-cfd1285ba59a)
*The Wazuh manager will alert us that a change has been made to the directory with a detailed report.*

The report contains useful information including the user, date/time changed, file type, and even the content of the file itself as can be seen below:
![details of directory change](https://github.com/user-attachments/assets/bf1d5302-de12-430a-9c67-071c6da469f5)
![details of directory change 2](https://github.com/user-attachments/assets/0931bb56-0b34-40c8-a837-1eee5f5114a2)
The Wazuh manager will also alert us to any files being monitored that are deleted using the same reporting method. If we are to delete the same example as above, this is the report we will recieve:
![file deleted flagged](https://github.com/user-attachments/assets/48b7b40c-1dc1-4662-9c4b-c95bcc808315)
![info about file deletion](https://github.com/user-attachments/assets/924a7a81-1e48-404d-925a-e3753371c2a4)
*The Wazuh manager like before will give us a full detailed report of the changes made to the agents files.*

### CIS Benchmarking
A CIS score is a security rating that shows how closely a system follows the security best practices defined by the CIS Benchmarks or the Center for Internet Security. This acts as a compliance score that tells the user how securely a system is configured. For example, if a benchmark has 100 controls and your system meets 80, then it has a CIS score of 80%. The higher the score, the more secure.
![CIS score](https://github.com/user-attachments/assets/af9590f9-febd-4b96-a888-1a9be178d1d0)
*In the Wazuh dahsboard, you'll find the overall score, passed/ failed controls, severity breakdowns, etc.*

When looking futher into the failed controls, we will be shown the reasoning for the importance of the control, as well as the remedy for fixing this control as seen below:
![remedy failures](https://github.com/user-attachments/assets/195e0efc-d4f7-437a-a1a0-962aefc264c5)
The CIS Benchmarking is a useful tool because it tells us how secure our system is, highlights weaknesses, shows us how to fix them, and tracks our progress over time.

### Threat Hunting
This section of the Wazuh manager is a central place where we can actively search for signs of malicious activity across our monitored agents allowing us to determine suspicious patterns, attacker behaviour, and IOC's. It turns wazuh from a simple alerting system into an active security investigation tool.
![security analysis](https://github.com/user-attachments/assets/17924c5e-a6fa-4ac7-9f26-b04efae695d4)
*The Wazuh dashboard will for example, alert us to any authentication failures.*
![security threat details](https://github.com/user-attachments/assets/a38c7c01-013b-47b4-9905-3de8b2b3eb13)

As stated before, most important files are scanned automatically without editing the **ossec.conf** file, but this also includes registry files.
![integrity scanned auto](https://github.com/user-attachments/assets/31ef4f36-c36b-42d7-8232-14e4db2fac7e)
*A few thousand registry keys will be scanned by default.*

Like directories, we can configure wazuh to monitor specific registry keys in the **ossec.conf** file like such:
![adding new key registry to config file](https://github.com/user-attachments/assets/4e1acf70-4452-4c48-b01b-5859d96bd2ad)
![change scan frequency to every 30 secs](https://github.com/user-attachments/assets/5f329c03-db90-4f69-ab7b-2153486337de)

*To simulate a key that would change in a real attack, we will choose the "Run" registry. We can also adjust the scan frequency of all selected files by editing the frequency value, this will give us reports every 30 seconds.*

![registry is being scanned](https://github.com/user-attachments/assets/8ef26c55-4666-4387-b830-9ad94cea9851)

*We verify if the chosen registry is being monitored within the Wazuh manager using the Inventory tab in the agent.*

To simulate this attack report, we can make changes to the registry key ourselves in the registry editor like shown below:
![New key added to windows run registry](https://github.com/user-attachments/assets/6539674c-3f56-4610-b7d6-ec8b476362fd)

*If we add a new string value for the "Run" registry, we should see a report in the dashboard within the 30 seconds we asked for.*

![registry changes flagged](https://github.com/user-attachments/assets/715d5070-eecc-4d8a-946b-dee1b6586380)

As expected, the Wazuh manager alerts us that there was suspicious activity in our monitored registry, and will continue to send us reports within the frequency we requested.

If an unknown user attempts to logon to the agent, the manager will alert us of the authentication failure and display information, such as the ID of the account attempting to be accessed as well as the reason for the failure, in this case being an incorrect password. Threat hunting is important because it helps us detect hidden attackers, stop breaches early, and understand what's really happening on our systems.

## 🛡️ Mitigation / Recommendations
What issues did I run into?
### Agent Never Connected
Upon first attempt of setting up an agent, I found that the agent was unable to be activated and would say **never connected** which stumped me for many hours. To narrow down the root cause, I ran down the checklist of troubleshooting issues for Wazuh installation.
1. First check the agent config file: run **sudo nano /var/ossec/etc/ossec.conf** and ensure the correct manager IP and port number are present.
   
   <img width="291" height="152" alt="image" src="https://github.com/user-attachments/assets/e22684a9-8a2a-47ff-8b8e-f5dce046dcf2" />

   *The IP being **10.38.1.117**and port number **1514***
3. Check network connectivity: We test if there is a connection to the manager with command: Ping **10.38.1.117** with port test nc -zv **10.38.1.117** 1514 which returned successfully.   
4. Check manager service: We can see if the manager is active and running with: **sudo systemctl status wazuh-manager**, which returned with both active and runing.
5. Check firewall and ports: To ensure the agent isn't being blocked by the ports, we will allow communication via tcp/udp on ports **1514** & **1515** with the following commands:
   
   <img width="305" height="147" alt="image" src="https://github.com/user-attachments/assets/3cbf2ff1-06d3-4ea9-b22e-b7a42afaf497" />

   I then checked the status of the agent again by running: sudo systemctl status wazuh-agent, which returned as agent running fixing our connection issue.
### Windows → Ubuntu Ping Troubleshooting
Upon first setting up the windows virtual machine, despite being on the same network as my Ubuntu machine I was unable to ping the manager. How I troubleshooted this issue was:
1. Verifying IP addresses are in the same subnet:
   
   <img width="359" height="271" alt="image" src="https://github.com/user-attachments/assets/79275520-e275-4f39-8f67-595ac069b09b" />
   
   Both machines shared the same subnet of **10.38.1.xx** and thus was not the root cause.
2. Check the Ubuntu firewall:
   
   <img width="344" height="392" alt="image" src="https://github.com/user-attachments/assets/b1229bbc-30a0-4dc2-aa9d-8f35ddd518db" />
   
   However, this did not fix the issue when reattempting to ping the Ubuntu machine from windows.
3. Check Windows firewall: It is common for windows by default to block ICMP and thus it must be configured manually through the windows defender firewall.

   <img width="466" height="173" alt="image" src="https://github.com/user-attachments/assets/9f0e77f3-5527-411b-963d-7f09e30eb3fd" />
   
   ![Screenshot 2026-03-19 211408](https://github.com/user-attachments/assets/97a76c85-70d1-45dc-bb63-08cfe0db9383)
   
   By enabling the ICMPv4-In/out rules, I was able to successfully ping both machines to eachother once again.
  
## 📚 What I Learned
