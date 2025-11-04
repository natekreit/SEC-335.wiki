[Back to Landing Page](https://github.com/natekreit/SEC-335/wiki/Landing-Page)
# Week 9 Journal
## Target IP addresses
Using the following command I was able to find all the hosts and their hostnames. More importantly the target host. As seen below it is gloin.shire.org (10.0.5.31).  
* `sudo nmap -sn 10.0.5.0/24 --dns-servers 10.0.5.22`  
<img width="672" height="596" alt="image" src="https://github.com/user-attachments/assets/21553449-e1f6-4fee-9783-d523bce962b4" />

## Discovery Vulnerability
Using the command below will show the services running on the target along with their ports and versions.  
* `sudo nmap -A 10.0.5.31 --dns-servers 10.0.5.22`  
<img width="1575" height="833" alt="image" src="https://github.com/user-attachments/assets/d9a596ed-6b55-4f5c-9ae2-7a5246f8b9f3" />

### Services
* OpenSSH for_Windows7.7 (Port 22)  
* Apache httpd 2.4.51 (Port 443)  
* Microsoft Terminal Service/RDP (Port 3389)  


## Foothold
To find a foothold I first searched the website to see if there was any information I could find there. Upon using the dirb command as seen below the target had hidden directories. The two I searched were the admin and the db directories. I was unable to find any information in the admin one as it was asking for login information so I moved onto the db directory.  
* `dirb https://10.0.5.31/entrance_exam/ -r -w`  
<img width="651" height="645" alt="image" src="https://github.com/user-attachments/assets/21392584-2051-4cb3-b14a-9112f86d19ac" />  

### DB page download findings
This is where I found a downloadable file in the DB directory, downloaded it and found a hash for the administrator account.  
<img width="827" height="709" alt="image" src="https://github.com/user-attachments/assets/a4b76cdf-17a5-45f9-89ef-ac335ec050e1" />  

### Hashcat crack  
At this point I used hashcat to crack the administrators password.  
*`sudo touch testfile.txt`  
*`echo "4214db3884e9cd913b49b5b44e49ae96" > testfile.txt`  
*`hashcat -m 0 -a 0 testfile.txt /usr/share/wordlists/rockyou.txt`  
<img width="785" height="448" alt="image" src="https://github.com/user-attachments/assets/c42c1a6b-df61-4c9f-a443-53b5885e8e2a" />  
This got me the password "Moria2Featon6".

## Root/Administrative Compromise
Gained administrator access with the command below.  
*`ssh Administrator@10.0.5.31`  
Then sign in with the password discovered above `Moria2Featon6`.  

### Root Flag
Upon signing in I used the `ls` command to see what was available. I then realized the flag was in front of me.  
<img width="718" height="568" alt="image" src="https://github.com/user-attachments/assets/df535d82-738c-4b8e-8947-c86d6cfe0700" />

### User Flag
After getting the root flag I was able to back into the other users (gloin) directory and obtain the flag from there as seen in the screenshot below.
<img width="661" height="786" alt="image" src="https://github.com/user-attachments/assets/01e8055b-6cfd-46e2-a3db-c411cc6bfd95" />



## Reflection
I initially had trouble finding a secondary page that worked for this target. Using the dirb command I was sure the exploitable page would be the admin page. Once I moved on from that I was fine. If the db directory was not publicly accessible I would not have been able to access the target and gain root access as quickly as I did.