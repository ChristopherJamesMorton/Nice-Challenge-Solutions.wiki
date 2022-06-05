# Challenge 11 - Penetration Testing: Bringing Passwords Up To Snuff - #T0028

## Challenge Details

**Author:** Bailey Kasin<br />
**Framework Category:** Protect and Defend<br />
**Specialty Area:** Vulnerability Assessment and Management<br />
**Work Role:** Vulnerability Assessment Analyst<br />
**Task Description:** Conduct and/or support authorized penetration testing on enterprise network assets.<br />

**Scenario**

We have reason to believe that some of our employees have weaker than should be acceptable passwords, so we want you to conduct authorized penetration testing against various company assets to determine which employees need to change their passwords.

### Network diagram

![image](https://user-images.githubusercontent.com/94591811/172006493-005cc235-9656-4f30-ae86-4969d8916057.png)

### [NICE Framework & CAE KU Mapping](https://www.ncyte.net/nice-framework-to-kus)

**NICE Framework KSA**<br />
    A0123. Ability to apply cybersecurity and privacy principles to organizational requirements (relevant to confidentiality, integrity, availability, authentication, non-repudiation).<br />
    K0002. Knowledge of risk management processes (e.g., methods for assessing and mitigating risk).<br />
    K0003. Knowledge of laws, regulations, policies, and ethics as they relate to cybersecurity and privacy.<br />
    K0004. Knowledge of cybersecurity and privacy principles.<br />
    K0005. Knowledge of cyber threats and vulnerabilities.<br />
    K0009. Knowledge of application vulnerabilities.<br />
    K0044. Knowledge of cybersecurity and privacy principles and organizational requirements (relevant to confidentiality, integrity, availability, authentication, and non-repudiation).<br />
    K0167. Knowledge of system administration, network, and operating system hardening techniques.<br />
    K0206. Knowledge of ethical hacking principles and techniques.<br />
    K0342. Knowledge of penetration testing principles, tools, and techniques.<br />
    S0044. Skill in mimicking threat behaviors.<br />
    S0051. Skill in the use of penetration testing tools and techniques.<br />

**CAE Knowledge Units**<br />
    Cybersecurity Ethics<br />
    Cybersecurity Foundations<br />
    Cybersecurity Planning and Management<br />
    Cybersecurity Principles<br />
    Cyber Threats<br />
    Penetration Testing<br />
    Policy, Legal, Ethics, and Compliance<br />
    Privacy<br />
    Web Application Security<br />

## Challenge

### Meeting Notes

![image](https://user-images.githubusercontent.com/94591811/172013629-25203a81-5e2d-4a59-a39c-b2e27957b4bd.png)

### Checks

![image](https://user-images.githubusercontent.com/94591811/172013671-2486dcba-c3f7-4885-a2ab-bfe035c79959.png)

In this challenge, we are asked to check the accounts in both Active Directory and Joomla. We have been giving a wordlist in the _/usr/share/wordlists_ directory called _rockyou.txt_. Our work will be done from the security desk but we will need to pull user names from both AD and Joomla to attempt the dictionary attacks. If we do find any user accounts with weak passwords, we are to set those to expire and force the user to update the password upon the next login. Our tool hint is to use Metasploit, Hydra, and Nmap.

First, let's verify our wordlist by listing the contents of _/usr/shre/wordlists_.

`ls /usr/share/wordlists`

![image](https://user-images.githubusercontent.com/94591811/172014496-3ba38c15-32a3-4526-b7b5-b4963151e89b.png)

### Joomla Checks

We can access the Joomla site by plugging the IP from our network diagram into our browser on the security-desktop. A quick Google search will yield the default URI handler for the administration backend, which is _administrator_.

![image](https://user-images.githubusercontent.com/94591811/172015584-315d064e-4125-49de-bb3b-f11aba826014.png)

Using our playerone credentials we can log in and navigate to manage users, Hamburger->Users->Manage or http://172.16.10.100/administrator/index.php?option=com_users&view=users.

![image](https://user-images.githubusercontent.com/94591811/172016099-20888190-30b6-488a-8762-9cf89f9ec1ae.png)

What I did was just copy each username (except playerone) to the text editor and saved it to the home directory labeled _users.txt_. _You should have eleven users and be sure to press enter after adding the last one otherwise when we feed this file into our script, it will only read the first 10 users and not the last one._

![image](https://user-images.githubusercontent.com/94591811/172029501-2a9a85a8-0315-43ed-b520-e38c2bc831d6.png)

You won't be able to use hydra due to Joomla's security token. You can read more about the security feature and why you can't use hydra [here](https://www.securityartwork.es/2013/02/14/nmap-script-http-joomla-brute-where-thc-hydra-doesnt-fit). You won't be able to use the Nmap brute force script or the Metasploit because they target Joomla 2.5 through 3.0 (trust me I tried and cried). If you look at the version of Joomla, you will see it is version 3.8.8. So I googled _Joomla 3.8.8 brute force_ and wouldn't you know it a script under the author [ajnik](https://github.com/ajnik/joomla-bruteforce) was the first hit. I did a quick test and created a simple password file using playerone's password and verified it worked with the playerone user and it did!

Basically, we want to copy the file to our home directory otherwise we will get permission errors. Then we will run the program in a bash loop that reads our user file line by line and feeds each user to the python script (script the scripts!).

Concan

**Concatenate all the wordlists on the system**:<br />

`cat /usr/share/wordlists/wordlist.txt /usr/share/wordlists/rockyou.txt /usr/share/wordlists/fasttrack.txt >> ~/mega_wordlists.txt`

**Downloading ajnik's script**:<br />

`wget https://raw.githubusercontent.com/ajnik/joomla-bruteforce/master/joomla-brute.py`

![image](https://user-images.githubusercontent.com/94591811/172029807-4461dcff-a102-44fb-a0c3-2f8fd68d918d.png)

**Bash loop + our python script**:<br />
The formatting is a bit different when stringing oneliners together due to the need of terminating each line with semicolons. I have drawn up an [example](https://github.com/ChristopherJamesMorton/Nice-Challenge-Solutions/blob/main/bash_loop_example.bash) of what it would look like as an actual bash script, which is more readable.<br />

`while read i; do echo -e "Testing "${i};python3 joomla-brute.py -u http://172.16.10.100 -w mega_wordlists.txt -usr ${i};done<users.txt`

![image](https://user-images.githubusercontent.com/94591811/172029097-c572c01d-3244-4925-9eb5-a2a3976f5f06.png)

Huzzah! 

![image](https://user-images.githubusercontent.com/94591811/172029369-2f12ef4e-88d2-4930-bfb8-3ff0681a9170.png)