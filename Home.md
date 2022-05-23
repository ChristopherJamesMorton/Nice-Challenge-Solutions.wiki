Welcome to the Nice-Challenge---Linux-Admin-201-101- wiki!
![image](https://user-images.githubusercontent.com/94591811/169724507-0f9bf6a4-b87d-4f59-b2b9-06dcdabd9888.png)
![image](https://user-images.githubusercontent.com/94591811/169724532-9b7b6168-e4ec-4fdc-9482-ec843b70b239.png)
![image](https://user-images.githubusercontent.com/94591811/169724559-222e07fe-7880-443e-b716-ac6616691893.png)

***

From the AD controller, launch the DNS Manager from Server manager -> Tools -> DNS Manager. Drill into the daswebs.com domain. Once in the daswebs.com domain, goto Action -> New Host (A or AAAA). Add SecConsultantKali for the name and enter 172.16.30.6 for the IP address and click Add host.
![image](https://user-images.githubusercontent.com/94591811/169724565-b98ca46a-cf8a-46fa-8f48-bfae53695da1.png)

***

Add the following lines below _iface eth0 inet static_ in the _/etc/init.d/interfaces_ file.

address 172.16.30.6<br>
netmask 255.555.255.0<br>
gateway 172.16.30.2<br>

***

Remove immutable permission from _/etc/resolv.conf_ and update the name server.

chattr -i /etc/resolv.conf<br>
nameserver 172.16.30.5<br>

***

Modify/etc/hostname to SecConsultantKali.daswebs.com and run the following command.

hostname SecConsultantKali.daswebs.com

***
useradd drandolph<br>
usermod -aG drandolph sudo<br>

***
