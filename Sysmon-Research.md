## Overview:

The goal of this Lab document is to detail the steps to installing Sysmon for Windows on a VM related to the MGMT system. This is part of the Sysinternals software package, which hosts a number of tools that can enhance and enrich your logs on whichever server is chosen. We will just install Sysmon and don’t need the full Sysinternals package. Alternatively, are many other tools to view logs with besides Wazuh, and can download the full package to achieve this. 

There will be links to all of the URLs used in the Lab at in Useful Documentation:

Here, Sysmon will be integrated into a Wazuh server through a client in order to view the logs in Wazuh. 

## Integration:

### Download Sysmon

Start by downloading Sysmon
Must use a specific sysconfig.xml file for specific alerts, shown in Useful Documentation:
Sysconfig.xml will be stored in Desktop for easy access?
Run the following command to install Sysmon and configure
	
Sysmon64.exe -accepteula -i C:\Users\remy\Desktop\sysconfig.xml

If done correctly,  Sysmon will be installed and started
All run in PowerShell

### Wazuh Client Configuration

The agent being used is mgmt02 
Configure the agent file in order to monitor the Sysmon logs
This is located in the following directory

C:\Program Files (x86)\ossec-agent\ossec

Add the following new lines to the end and then save the config file

<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
Make sure to restart the agent to apply changes, see the Comments:
There is a way to access these logs, actually, this is done locally through the event viewer

Then navigate to logs finally to see the logs showing that Powershell is being run
This is because Powershell was used to configure the agent

### Wazuh Manager Configuration
Will need to add a rule to the Wazuh Manager
Add the following under rules, then restart the agent
	
	<group name="sysmon,">
    <rule id="255000" level="12">
    <if_group>sysmon_event1</if_group>
    <field name="sysmon.image">\\powershell.exe||\\.ps1||\\.ps2</field>
    <description>Sysmon - Event 1: Bad exe: $(sysmon.image)</description>
   <group>sysmon_event1,powershell_execution,</group>
   </rule>
</group>

Configured correctly, you should start receiving messages under security events
Should be high priority level events



## Useful Documentation:

The link to download Sysmon
https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon

Sysconfig.xml

<Sysmon schemaversion="4.83">
 <HashAlgorithms>md5</HashAlgorithms>
 <EventFiltering>
 <!--SYSMON EVENT ID 1 : PROCESS CREATION-->
 <ProcessCreate onmatch="include">
 <Image condition="contains">powershell.exe</Image>
 </ProcessCreate>
 <!--SYSMON EVENT ID 2 : FILE CREATION TIME RETROACTIVELY CHANGED IN THE FILESYSTEM-->
 <FileCreateTime onmatch="include"></FileCreateTime>
 <!--SYSMON EVENT ID 3 : NETWORK CONNECTION INITIATED-->
 <NetworkConnect onmatch="include"></NetworkConnect>
 <!--SYSMON EVENT ID 4 : RESERVED FOR SYSMON STATUS MESSAGES, THIS LINE IS INCLUDED FOR DOCUMENTATION PURPOSES ONLY-->
 <!--SYSMON EVENT ID 5 : PROCESS ENDED-->
 <ProcessTerminate onmatch="include"></ProcessTerminate>
 <!--SYSMON EVENT ID 6 : DRIVER LOADED INTO KERNEL-->
 <DriverLoad onmatch="include"></DriverLoad> 
 <!--SYSMON EVENT ID 7 : DLL (IMAGE) LOADED BY PROCESS-->
 <ImageLoad onmatch="include"></ImageLoad>
 <!--SYSMON EVENT ID 8 : REMOTE THREAD CREATED-->
 <CreateRemoteThread onmatch="include"></CreateRemoteThread>
 <!--SYSMON EVENT ID 9 : RAW DISK ACCESS-->
 <RawAccessRead onmatch="include"></RawAccessRead> 
 <!--SYSMON EVENT ID 10 : INTER-PROCESS ACCESS-->
 <ProcessAccess onmatch="include"></ProcessAccess>
 <!--SYSMON EVENT ID 11 : FILE CREATED-->
 <FileCreate onmatch="include"></FileCreate>
 <!--SYSMON EVENT ID 12 & 13 & 14 : REGISTRY MODIFICATION-->
 <RegistryEvent onmatch="include"></RegistryEvent>
 <!--SYSMON EVENT ID 15 : ALTERNATE DATA STREAM CREATED-->
 <FileCreateStreamHash onmatch="include"></FileCreateStreamHash> 
 <PipeEvent onmatch="include"></PipeEvent>
 </EventFiltering>
</Sysmon>

Interesting “cheat sheet” that just shows more integration of your logs with Sysmon
https://static1.squarespace.com/static/552092d5e4b0661088167e5c/t/5d5588b51fd81f0001471db4/1565886646582/Windows+Sysmon+Logging+Cheat+Sheet_Aug_2019.pdf

## Comments:

Initially, I had trouble with the Wazuh agent and getting the Sysmon logs to actually show up. One way to resolve issues is to use the commands to restart agents, therefore, apply the changes by restating them.

NET START WazuhSvc
NET STOP WazuhSvc

There was an interesting issue that occurred as I was playing around with my firewalls and configurations to get the Sysmon feeds to work through a client. Specifically, my mgmt system went offline right at the end and can’t show the Wazuh logs. 

