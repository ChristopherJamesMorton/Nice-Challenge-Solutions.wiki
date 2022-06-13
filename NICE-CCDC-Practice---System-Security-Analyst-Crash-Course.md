# THIS WALKTHROUGH IS NOT COMPLETE OR FINISHED


![image](https://user-images.githubusercontent.com/94591811/173262201-400d34db-1625-4265-88d6-5104444b2006.png)

![image](https://user-images.githubusercontent.com/94591811/173262207-c386ee99-5b81-4a2e-8e18-cb1224163613.png)

![image](https://user-images.githubusercontent.com/94591811/173262219-392c90ec-1372-402e-b7d5-8dfbb5ff66dc.png)

![image](https://user-images.githubusercontent.com/94591811/173262229-3e8a794a-6def-4b83-91c3-1a2f91148044.png)


AD Accounts That Do Need a Password Reset Are Marked for One

`ldapsearch -x -b "dc=daswebs,dc=com" -H ldap://172.16.30.5 -D "cn=playerone,cn=Users,dc=daswebs,dc=com" -W "(objectclass=User)" | grep sAMAccountName | grep -v "$\$\|sshd\|sshd_server" | cut -d" " -f2- >> AD_USERS.txt`

`cp /usr/share/wordlists/rockyou.txt .`

`hydra -L AD_USERS.txt -P rockyou.txt -m Both -t16 smb://172.16.30.5`

![image](https://user-images.githubusercontent.com/94591811/173262284-29338453-5cdc-43e4-b4e8-c800988df9a2.png)

Dev-Web Security Recommendations Implemented

`docker exec -it daspress /bin/bash`

![image](https://user-images.githubusercontent.com/94591811/173262561-d71d3811-ddf3-4653-9d2a-d3ac89c00885.png)

`chown -R www-data .`

`find -type f -exec chmod 0644 {} \;`

`find -type d -exec chmod 0755 {} \;`

![image](https://user-images.githubusercontent.com/94591811/173262579-98a8343b-9f30-4df4-bb95-b63a42dc956a.png)

Nessus SSH Problems Addressed

`vi /etc/ssh/sshd_config`

> ciphers aes128-ctr,aes192-ctr,aes256-ctr

> macs hmac-sha1,umac-64@openssh.com,hmac-sha2-256,hmac-sha2-512

![image](https://user-images.githubusercontent.com/94591811/173262661-fcdfece7-80dc-46bd-923b-527512aa9194.png)

`systemctl restart sshd.service`






