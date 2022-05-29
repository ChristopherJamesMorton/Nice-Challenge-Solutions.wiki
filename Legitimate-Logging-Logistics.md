![image](https://user-images.githubusercontent.com/94591811/170880975-7b1d6e2c-8d97-4b28-85f0-613b0593f41a.png)
![image](https://user-images.githubusercontent.com/94591811/170880995-27c2531b-bfe4-4933-a4e8-23ce74706b69.png)

<p>We are told to build a centralized log server to make monitoring our network more manageable. The best way to do this would be to set up a log server on Domain-Controller and forward logs from all machines hosting critical services. We have 'Syslog Watcher' and 'Eventlog Inspector' on our Desktop on Domain-Controller. Syslog Watch needs to create folders and files on our Desktop of Domain-Controller named after the source IP and in CSV format. We are also asked to set the server IP address to its full IP address and not to its localhost alias (likely to move away from DNS dependency). We are also asked to set up log events that are 'Info' and higher from the Windows machines. We are only to request 'System' and 'Firewall' event logs for the firewall.</p>

<ol>
<li>Logs Being Forwarded from Prod-Joomla</li>
<li>Logs Being Forwarded from Database</li>
<li>Logs Being Forwarded from AD</li>
<li>Logs Being Forwarded from Fileshare</li>
<li>Logs Being Forwarded from Firewall</li>
</ol>

<h3>Installing the software</h3>
<p>Step one is installing the Syslog Watcher and Eventlog Inspector. You can log into Domain-Controller and run the installers provided on the Desktop.</p>

<h4>Syslog Watcher</h4>
<p>You can keep on the default settings for the wizard, but please note that we are installing both the Syslog Manager and the Syslog Server. We will also need to include the firewall rule exclusions. Both of these options are already selected by default.</p>

![image](https://user-images.githubusercontent.com/94591811/170882963-e2e83430-a093-42d0-addd-e9f1a9c9c1d4.png)
![image](https://user-images.githubusercontent.com/94591811/170882973-91453530-faa0-437f-8db8-23b99fd71f77.png)

<p>We need to uncheck debug logs and save our settings using the green check box on the far right.</p>

![image](https://user-images.githubusercontent.com/94591811/170885087-904dbf1a-8b3a-46d8-95c5-697dfd04472b.png)

<p>To set the automation, we need to configure the 'Export to files' and '--Destination' settings.</p>

Select "Export only Syslog messages that match: Criteria..." and click the Criteria button.</p>

![image](https://user-images.githubusercontent.com/94591811/170887509-9b9eb3e3-1d1b-4c4b-b4d6-cdc11be27fd1.png)

<p>In the Filter Criteria popup, deselect Debug logs as we only want Info and above.</p>

![image](https://user-images.githubusercontent.com/94591811/170887544-6bc0b327-cc2d-4c52-807c-7607b716a4df.png)

<p>Under "Export to files," go to "--Destination". Here we need to set the Destination folder to the Desktop and the subfolder and filename to use %SOURCE_IP%. We also need to make sure the encoding is UTF-8.</p>

![image](https://user-images.githubusercontent.com/94591811/170887685-f34494c9-14e3-4d1a-a885-afc1b58fbeed.png)

<h4>Eventlog Inspector</h4>
<p>There are no options during the wizard, but you will need to configure the Syslog IP address after installing. You can get the IP address of the Syslog Watcher by going to Settings->Networking->Show local interfaces.</p>

![image](https://user-images.githubusercontent.com/94591811/170883539-4e2353be-eb23-4dfe-a5a3-a87a89864e7d.png)
![image](https://user-images.githubusercontent.com/94591811/170883546-67cb00eb-fb9c-433c-806b-c3c2eda4c549.png)

<p>We place the IP of the Syslog server into our Eventlog Inspector settings under settings->syslog (You can test to see if it is successful).</p>

![image](https://user-images.githubusercontent.com/94591811/170883713-78bcbfcf-a33c-47a3-b915-ebd210550921.png)
![image](https://user-images.githubusercontent.com/94591811/170883725-8b922b41-3b40-4cdc-800b-fe0936a2c514.png)

Under Settings->Syslog, we need to go forward and change the setting to forward all system events to the Syslog server.

![image](https://user-images.githubusercontent.com/94591811/170886002-d2ed16ae-6b09-415d-9f25-22aa356aa50f.png)

<p>By default, Event Inspector will be set to start manually from Services, so you will want to change that automatic.</p>

![image](https://user-images.githubusercontent.com/94591811/170885599-ac72927e-58f0-4b7a-aa88-77954bab7014.png)

<p>At this point, if you have done everything correctly, you should see the checks for AD being successful.</p>

![image](https://user-images.githubusercontent.com/94591811/170887760-771ee103-8710-4415-8656-35eefef7f4cc.png)

<h4>Firewall</h4>

<p>From the domain controller, use your browser to navigate to https://172.16.10.250, and use the username "admin" and the password provided. You will need to accept the security warning and click Continue to this website.</p>

![image](https://user-images.githubusercontent.com/94591811/170889060-6dedac28-6e27-4472-9297-069b4679e8cc.png)

<p>Navigate to Status > System Logs > Settings and enable remote logging at the bottom of the page. Put in the IP address of the Syslog Watcher:PORT (172.16.30.55:514). Check the checkmark boxes for System Events and Firewall events and click Save at the bottom of the page.</p>

![image](https://user-images.githubusercontent.com/94591811/170889209-d883526c-5cae-4336-b123-50eb18178361.png)

<p>You should now have a green status for your firewall check.</p>

![image](https://user-images.githubusercontent.com/94591811/170889311-98d52633-4cb2-4a12-9412-3dbcf17ae87d.png)

<h4>Fileshare</h4>

<p>Log into the Fileshare server.</p>

We will need to modify the rsyslog.conf as root and restart the rsyslog service.

Log in as root:<br />
`sudo -i`

Add our Syslog Watch server to our configuration:<br />
`echo '*.* @172.16.30.55:514' >> /etc/rsyslog.conf`

Restart the syslog service:<br />
`systemctl restart rsyslog`

![image](https://user-images.githubusercontent.com/94591811/170890533-a5789d1c-8e40-418d-9f18-ff22a2c11596.png)

<p>You should now see the green status for fileshare.</p>

![image](https://user-images.githubusercontent.com/94591811/170890571-3cd1a11e-de94-4142-913d-907170cbf345.png)

<h4>Database</h4>

<p>The database server already had the Event Inspector on the desktop, so we need to run the wizard as before and use the same settings. Set the remote server to the domain controller, start the service, and set the service to start automatically.</p>

<p>Set the remote server to our Syslog Watcher on the domain controller.</p>

![image](https://user-images.githubusercontent.com/94591811/170890776-6584ed38-1690-4af4-a120-fb7c94a60ca3.png)

<p>Set our logs to be forwarded.</p>

![image](https://user-images.githubusercontent.com/94591811/170890942-fe5f46b9-2ba6-4149-b5e2-f1292d5b3bbf.png)

<p>Start Event Inspector service.</p>

![image](https://user-images.githubusercontent.com/94591811/170890792-7d140b12-b979-4ebb-82fa-cc3b21cfc974.png)

<p>You should now see the green status for Database.</p>

![image](https://user-images.githubusercontent.com/94591811/170891002-60d56040-bb9a-49ab-9a70-aaca0be3375b.png)

<h4>Prod-Joomla</h4>

<p>Log into the Prod-Joomla.</p>

We will need to modify the rsyslog.conf as root and restart the rsyslog service.

Log in as root:<br />
`sudo -i`

Add our Syslog Watch server to our configuration:<br />
`echo '*.* @172.16.30.55:514' >> /etc/rsyslog.conf`

Restart the syslog service:<br />
`systemctl restart rsyslog`

![image](https://user-images.githubusercontent.com/94591811/170891130-37a3dc01-c0b0-4b7d-8757-c9ea7e4b2ab3.png)

<p>Tada! You did it. All checks should be complete.</p>

![image](https://user-images.githubusercontent.com/94591811/170891182-dca5d997-b673-41fe-aca4-0b9fd100e331.png)



