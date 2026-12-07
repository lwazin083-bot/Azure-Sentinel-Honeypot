# Azure-Sentinel-Honeypot
A Windows VM was deliberately exposed to the internet as a honeypot in Azure (resource group <b>hp-rg</b>, Virtual Machine - <b>corpnet99</b>) with ports opened. The virtual machine was monitored through Microsoft Sentinel over roughly 24 hours. The honeypot recorded multitudes of unique <b>attacking IP addresses</b>, <b>Brute force</b> attempts originating from multiple locations globally. No successful (4624) unauthorised logons occurred.
<br/>
<br/>
<h2>Why this work matters</h2>
This is throws us into real building and operating detection coverage against real adversary activity end to end, rather than just studying attacks in the abstract. This project aimed at translating actual security operations work.
<br/>
<ul>
  <li><b>Detection Engineering, not just detection:</b> Rather than just consuming pre-built sample data, this project required standing up the full telemetry pipeline from zero - NSG rules, a Data Collection Rule, and Azure Monitor Agent deployment.</li>
  <li><b>Working with unsolicited, real-world attacker data:</b>The unique attacking IPs captured here are live internet noise, requiring independent verification (cross-referencing 4624/4625 events, running the IPs through platforms like AbuseIPDB) before drawing conclusions.</li>
  <li><b>Demonstrability:</b> The result is a reproducible lab with real metrics (attempt counts, geographic spread, timeline) </li>
</ul>
<br/>
<br/>
<p align="center">
Create a resorce group in Azure. <br/>
<img src="https://i.imgur.com/iLGEnRx.png" height="80%" width="80%"/>
<br/>
<br/>
Create a virtual network to which we will attach our honeypot VM. <br/>
<img src="https://i.imgur.com/AtZFBkE.png" height="80%" width="80%"/>
<br/>
<br/>
Create and deploy the Virtual Machine (<b>corpnet99</b>. <br/>
<img src="https://i.imgur.com/luBY7H2.png" height="80%" width="80%"/>
<br/>
<br/>
configure security rule in the Network security group (in this case, rendering the virtual machine vulnerable to attacks<br/>
<img src="https://i.imgur.com/Zjke8nm.png" height="80%" width="80%"/>
<br/>
<br/>
RDP into the virtual machine and disable the Windows Firewall<br/>
<img src="https://i.imgur.com/v4EZmkz.png" height="80%" width="80%"/>
<br/>
<br/>
Ping the VM through my own computer to make sure that we can reach it. <br/>
<img src="https://i.imgur.com/V3kXUUC.png" height="80%" width="80%"/>
<br/>
<br/>
Create a Log analytics workspace. <br/>
<img src="https://i.imgur.com/E7y4FvP.png" height="80%" width="80%"/>
<br/>
<br/>
Connect the workspace to Microsoft Sentinel<br/>
<img src="https://i.imgur.com/sWSYkTl.png" height="80%" width="80%"/>
<br/>
<br/>
In Sentinel, Install the <b>Windows Security Events</b> connector.<br/>
<img src="https://i.imgur.com/lTaOevD.png" height="80%" width="80%"/>
<br/>
<img src="https://i.imgur.com/lgXkJMf.png" height="80%" width="80%"/>
<br/>
<br/>
Create a Data Collection Rule so that our VM can forward logs into the log analytics workspace so that we can access the logs from our SIEM <br/>
<img src="https://i.imgur.com/DHAaNGy.png" height="80%" width="80%"/>
<br/>
<img src="https://i.imgur.com/GoN4HK2.png" height="80%" width="80%"/>
<br/>
<br/>
The Azure Monitor Agent has been deployed to our VM. <br/>
<img src="https://i.imgur.com/zz9cINt.png" height="80%" width="80%"/>
<br/>
<br/>
Verify log forwarding. <br/>
<img src="https://i.imgur.com/rzQlaSK.png" height="80%" width="80%"/>
<br/>
<br/>
In the Defender portal, using KQL, we can go through the data captured by our SIEM monitoring the VM, and as it turns out, we have picked up more than a handful of <b>failed logons (4625)</b>. <br/>
<img src="https://i.imgur.com/MalUWzQ.png" height="80%" width="80%"/>
<br/>
<br/>
Looking at the IPs associated with the failed logons. <br/>
<img src="https://i.imgur.com/M2sMzxZ.png" height="80%" width="80%"/>
<br/>
IP <b>80.94.95.83</b> appears to be the loudest with what looks like multiple accounts, <b>'ADMIN', 'ADMINISTRATOR', 'USER', 'BACKUP', 'ADMINISTRADOR', 'Test', </b> and <b>'SYSTEM'.</b> An automated username spray with a common-account word-list (note the spanish 'ADMINISTRADOR'). IPs 5.182.34.56 (1448 on ADMINISTRATOR) and 157.15.117.26 (3104 on administrator) are sing-account brute-forcers. <br/>
<img src="https://i.imgur.com/nR3XRMB.png" height="80%" width="80%"/>
<br/>
<img src="https://i.imgur.com/dcjv4Un.png" height="80%" width="80%"/>
<br/>
<br/>
Looking at attempts by attempts. <br/>
<img src="https://i.imgur.com/Htk046u.png" height="80%" width="80%"/>
<br/>
The heaviest campaign indeed came from IP <b>80.94.95.83</b> at 24610 attempts (none successful), while IP <b>157.15.177.26</b> is at 3104 attempts in about an hour, then it stopped. <br/>
<img src="https://i.imgur.com/4pupKYU.png" height="80%" width="80%"/>
<br/>
<br/>
Running the <b>80.94.95.83</b> IP through <b>AbuseIPDB</b> <br/>
<img src="https://i.imgur.com/zV7ueeu.png" height="80%" width="80%"/>
<br/>
<br/>
Some visualization by means of a line graph <br/>
<img src="https://i.imgur.com/UkeCo3V.png" height="80%" width="80%"/>
<br/>
The IP ran a sustained automated spray for roughly 8 hours, while a long trail of smaller IPs probed opportunistically. 
<img src="https://i.imgur.com/1yHcL4p.png" height="80%" width="80%"/>
<br/>
<br/>
The <b>46.245.99.226</b> IP is another dominant IP that got ran through <b>AbuseIPDB</b> <br/>
<img src="https://i.imgur.com/wgPXMV8.png" height="80%" width="80%"/>
<br/>
<br/>
Where might our attackers be attacking from? <br/>
<img src="https://i.imgur.com/Tgbu4ag.png" height="80%" width="80%"/>
<br/>
<img src="https://i.imgur.com/3FA7PxR.png" height="80%" width="80%"/>
<br/>
<img src="https://i.imgur.com/Te1o11o.png" height="80%" width="80%"/>
<br/>
<br/>
Of the <b>4624s</b>, no unauthorized logon against the VM has been successful.























