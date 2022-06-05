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

## Tools

* [ajnik's script](https://github.com/ajnik/joomla-bruteforce)

* [0rbz's script](https://github.com/0rbz/JoomBrute)

* [Chris' (that me!) updates to JoomBrute](https://github.com/ChristopherJamesMorton/JoomBrute/blob/patch-1/joombrute.py)

* ldapsearch

* [THC Hyrda](https://github.com/vanhauser-thc/thc-hydra)

## Challenge

### Meeting Notes

![image](https://user-images.githubusercontent.com/94591811/172013629-25203a81-5e2d-4a59-a39c-b2e27957b4bd.png)

### Checks

![image](https://user-images.githubusercontent.com/94591811/172013671-2486dcba-c3f7-4885-a2ab-bfe035c79959.png)

In this challenge, we are asked to check the accounts in both Active Directory and Joomla. We have been giving a wordlist in the _/usr/share/wordlists_ directory called _rockyou.txt_. Our work will be done from the security desk, but we will need to pull user names from AD and Joomla to attempt the dictionary attacks. If we find any user accounts with weak passwords, we are to set those to expire and force the user to update the password upon the next login. Our tool hint is to use Metasploit, Hydra, and Nmap.

First, let's verify our wordlist by listing the contents of _/usr/shre/wordlists_.

`ls /usr/share/wordlists`

![image](https://user-images.githubusercontent.com/94591811/172014496-3ba38c15-32a3-4526-b7b5-b4963151e89b.png)

### Joomla Checks

#### Method One

We can access the Joomla site by plugging the IP from our network diagram into our browser on the security desktop. A quick Google search will yield the default URI handler for the administration backend, which is _administrator_.

![image](https://user-images.githubusercontent.com/94591811/172015584-315d064e-4125-49de-bb3b-f11aba826014.png)

Using our playerone credentials, we can log in and navigate to manage users, Hamburger->Users->Manage or http://172.16.10.100/administrator/index.php?option=com_users&view=users.

![image](https://user-images.githubusercontent.com/94591811/172016099-20888190-30b6-488a-8762-9cf89f9ec1ae.png)

I copied each username (except playerone) to the text editor and saved it to the home directory labeled _users.txt_. _You should have eleven users, and be sure to press enter after adding the last one to ensure a trailing carriage return. When we feed this file into our script, it will only read the first ten users and not the last one. This is actually how I found that tclark and manderson are the ones you need to toggle. If you run the programs only using the rockyou.txt and don't include tclark, only manderson is discovered. A quick process of elimination told me to try manderson and tclark, and it worked!_

![image](https://user-images.githubusercontent.com/94591811/172029501-2a9a85a8-0315-43ed-b520-e38c2bc831d6.png)

You won't be able to use hydra due to Joomla's security token. You can read more about the security feature and why you can't use hydra [here](https://www.securityartwork.es/2013/02/14/nmap-script-http-joomla-brute-where-thc-hydra-doesnt-fit). You won't be able to use the Nmap brute force script or the Metasploit because they target Joomla 2.5 through 3.0 (trust me I tried and cried). If you look at the version of Joomla, you will see it is version 3.8.1. So I googled _Joomla 3.8.1 brute force_ and, wouldn't you know it, a script under the author [ajnik](https://github.com/ajnik/joomla-bruteforce) was the first hit. I did a quick test and created a simple password file using playerone's password and verified it worked with the playerone user, and it did!

We want to copy the file to our home directory, or we will get permission errors. Then we will run the program in a bash loop that reads our user file line by line and feeds each user to the python script (script the scripts!).

**Concatenate all the wordlists on the system**:<br />

`cat /usr/share/wordlists/wordlist.txt /usr/share/wordlists/rockyou.txt /usr/share/wordlists/fasttrack.txt >> ~/mega_wordlists.txt`

**Downloading ajnik's script**:<br />

`wget https://raw.githubusercontent.com/ajnik/joomla-bruteforce/master/joomla-brute.py`

![image](https://user-images.githubusercontent.com/94591811/172035955-239d93cc-83e6-4524-86e6-2edde166f1e0.png)

**Bash loop + our python script**:<br />
The formatting is slightly different when stringing oneliners together due to the need to terminate each line with semicolons. I have drawn up an [example](https://github.com/ChristopherJamesMorton/Nice-Challenge-Solutions/blob/main/bash_loop_example.bash) of what it would look like as an actual bash script, which is more readable.<br />

`while read i; do echo -e "Testing "${i};python3 joomla-brute.py -u http://172.16.10.100 -w mega_wordlists.txt -usr ${i};done<users.txt`

![image](https://user-images.githubusercontent.com/94591811/172035796-043d21a4-9623-4f62-95fa-e7d48738b7cb.png)

Huzzah! 

![image](https://user-images.githubusercontent.com/94591811/172029369-2f12ef4e-88d2-4930-bfb8-3ff0681a9170.png)

#### Method two (the long journey)

If we go back to our Google searches (Joomla 3.8.1 brute force), we find a second tool kit named JoomBrute as our second result. There were many problems with this tool kit. JoomBrute was created in python2.7, which is End of Life (EoL), and while this isn't too big of a problem outside of not being developed anymore, I did come across issues with dependencies to get it working. The big issue here was that even after I ended up getting the dependencies installed, the dang thing still did not work (GRRRRRRRRRR). I ended up doing more research, and I found a solution that added two additional lines to the code. You won't have to do this as I have forked the project, and you can download my version directly. 

**Installing the dependencies**:

`sudo apt install python-pip`

`sudo python2.7 -m pip install robobrowser`

`sudo python2.7 -m pip install cached_property`

![image](https://user-images.githubusercontent.com/94591811/172057082-c3668b52-197d-4a95-af75-2ae11fe0916d.png)

![image](https://user-images.githubusercontent.com/94591811/172057091-d78d2338-6e8f-416f-a012-000b9200930a.png)

![image](https://user-images.githubusercontent.com/94591811/172057098-aa55f6df-05b3-4920-aea5-0539bfae36bf.png)

**Download Chris' forked version**:<br />

`wget https://github.com/ChristopherJamesMorton/JoomBrute/blob/patch-1/joombrute.py`

![image](https://user-images.githubusercontent.com/94591811/172057246-88bda463-dafe-4d97-b318-bc1bb6b91bbe.png)

You could probably use our loop from earlier, but you would need to add _| grep Cracked_ to the command function line due to the program's output. I will not do this but feel free to try this yourself. In my example, we will attempt manderson, but you would have to go through each user using this method. 

`python2.7 JoomBrute.py --url http://172.16.10.100/administrator --username manderson --wordlist mega_wordlists.txt`

![image](https://user-images.githubusercontent.com/94591811/172057451-c9ef9899-a1b1-4a63-aa2a-b1cafb86e4ae.png)

![image](https://user-images.githubusercontent.com/94591811/172057458-f31c6b7a-5e78-4ca7-aad3-83bb32618d56.png)

If you do this for every user, you will find that tclark does not appear in the cracked password. It is also strange that the admin user is and should defiantly be toggled to update their password. To get the check marks, I did need to toggle tclark and manderson, but not admin (cry). I'm not sure if the challenge is broken, but I know that for my solution, only manderson and tclark needed to be toggled for password changes. 

Huzzah! 

![image](https://user-images.githubusercontent.com/94591811/172029369-2f12ef4e-88d2-4930-bfb8-3ff0681a9170.png)


### Active Directory Checks

I'm not going to go in-depth over ldapsearch, but you can learn more about how to use the command [here](https://devconnected.com/how-to-search-ldap-using-ldapsearch-examples). 

**Pull our users from AD using ldapsearch**:
I would recommend that you look at the output without the grep commands to see the actual ldapsearch results. 

Copy your output and save it to a text file called users2.txt.

`ldapsearch -x -b "dc=prettysafeelectronics,dc=io" -H ldap://172.16.30.55 -D "cn=playerone,cn=Users,dc=prettysafeelectronics,dc=io" -W "(objectclass=User)" | grep sAMAccountName | grep -v "$\$\|sshd\|sshd_server"`

**ldapsearch -x -b "dc=prettysafeelectronics,dc=io" -H ldap://172.16.30.55 -D "cn-playerone,cn=Users,dc=prettysafeelectronics,dc=io" -W "(objectclass=User)"** - Our ldapsearch string to query for user accounts.<br />

**grep sAMAccountName** - greping for line item sAMAccountName which is our account names<br />

**grep -v "$\\$\|sshd\|sshd_server"** - grep -v ignores strings. $ in regex tells grep to search matches trailing the string EXAMPLE$. You can use pipes to search multiple strings at once, so _grep "sshd\|sshd_server"_ would look for both strings sshd and sshd_server (the \ is escaping the pipe).<br />

![image](https://user-images.githubusercontent.com/94591811/172065215-d6813bab-bf92-43e1-a377-ec7a11812952.png)

Next, I had to see what ports to exploit for the AD server using Nmap.

`nmap -Pn 172.16.3055`

![image](https://user-images.githubusercontent.com/94591811/172062748-b38131ac-07ea-46dc-b05b-15701a5c473d.png)

Using the following site, https://securitytutorials.co.uk/brute-forcing-passwords-with-thc-hydra, I came up with the command _hydra -t 4 -f -l $USER -P rockyou.txt ssh://172.16.30.55_. As you can see port 22 is open for SSH connections. Now we can use our user list and hydra to start the attack. Of course, doing this for each user would be slow so let's reuse our loop.

Run our command in a loop using our user list:

`while read i; do echo -e ${i};hydra -t 4 -f -l ${i} -P rockyou.txt ssh://172.16.30.55;done<users2.txt`

![image](https://user-images.githubusercontent.com/94591811/172065352-fef86afb-be21-468c-a1cd-c8e4f98dd23d.png)

Using patator vs hydra is much faster and straight forward:

`patator ssh_login host=172.16.10.100 user=FILE0 password=FILE1 0=users2.txt 1=mega_wordlist.txt -x ignore:mesg=’Authentication failed’`

![image](https://user-images.githubusercontent.com/94591811/172072615-ef0e5b92-fa16-4b03-8a98-65ebb89d2b4b.png)

