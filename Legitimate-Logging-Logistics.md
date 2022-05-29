![image](https://user-images.githubusercontent.com/94591811/170880975-7b1d6e2c-8d97-4b28-85f0-613b0593f41a.png)
![image](https://user-images.githubusercontent.com/94591811/170880995-27c2531b-bfe4-4933-a4e8-23ce74706b69.png)

<p>We are told to build a centralized log server to make monitoring our network more manageable. The best way to do this would be to set up a log server on Domain-Controller and forward logs to it from all machines hosting critical services. We have 'Syslog Watcher' and 'Eventlog Inspector' on our desktop on Domain-Controller. Syslog Watch needs to create folders and files on our desktop of Domain-Controller that are named after the source IP and be in CSV format. We are also asked to set the server IP address to its full IP address and not to its localhost alias (likely to move away from DNS dependency). We are also asked to set up log events that are 'Info' and higher from the Windows machines. We are only to request 'System' and 'Firewall' event logs for the firewall.</p>

<ol>
<li>Logs Being Forwarded from Prod-Joomla</li>
<li>Logs Being Forwarded from Database</li>
<li>Logs Being Forwarded from AD</li>
<li>Logs Being Forwarded from Fileshare</li>
<li>Logs Being Forwarded from Firewall</li>
</ol>

<h3>Installing the software</h3>
<p>Step one is installing both the Syslog Watcher and Eventlog Inspector. You can log into Domain-Controller and run the installers provided on the desktop.</p>

<h4>Syslog Watcher</h4>
<p>You can keep on the default settings for the wizard but please note that we are installing both the Syslog Manager and the Syslog Server. We will also need to include the firewall rule exclusions. Both of these options are already selected by default.</p>

![image](https://user-images.githubusercontent.com/94591811/170882963-e2e83430-a093-42d0-addd-e9f1a9c9c1d4.png)
![image](https://user-images.githubusercontent.com/94591811/170882973-91453530-faa0-437f-8db8-23b99fd71f77.png)


