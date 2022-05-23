Welcome to the Nice-Challenge---Linux-Admin-201-101- wiki!
![image](https://user-images.githubusercontent.com/94591811/169724507-0f9bf6a4-b87d-4f59-b2b9-06dcdabd9888.png)
![image](https://user-images.githubusercontent.com/94591811/169724532-9b7b6168-e4ec-4fdc-9482-ec843b70b239.png)
![image](https://user-images.githubusercontent.com/94591811/169724559-222e07fe-7880-443e-b716-ac6616691893.png)

**********************
From the AD controller, launch the DNS Manager from Server manager -> Tools -> DNS Manager. Drill into the daswebs.com domain. Once in daswebs.com domain, goto Action -> New Host (A or AAAA). Add SecConsultantKali for the name and enter 172.16.30.6 for the IP address and click Add host.
![image](https://user-images.githubusercontent.com/94591811/169724565-b98ca46a-cf8a-46fa-8f48-bfae53695da1.png)
**********************

**********************
add the following lines below 'iface eth0 inet static' in the '/etc/init.d/interfaces' file.

address 172.16.30.6
netmask 255.555.255.0
gateway 172.16.30.2
![image](https://user-images.githubusercontent.com/94591811/169724582-0208a1c1-2c75-4ab0-aa6d-19ecc78dbd7a.png)
**********************

**********************
remove immutable permission from /etc/resolv.conf and update the name server.

chattr -i /etc/resolv.conf
nameserver 172.16.30.5
**********************

**********************
Modify/etc/hostname to SecConsultantKali.daswebs.com and run the following command.

hostname SecConsultantKali.daswebs.com
**********************

**********************
useradd drandolph
usermod -aG drandolph sudo
**********************