[Back to Landing Page](https://github.com/natekreit/SEC-335/wiki/Landing-Page)
# Week 10 Journal
## Target IP addresses
Using the following command I was able to find all the hosts and their hostnames. More importantly the target host. As seen below it is nancurunir.shire.org (10.0.5.28).  
* `sudo nmap -sn 10.0.5.0/24 --dns-servers 10.0.5.22`  
<img width="681" height="591" alt="image" src="https://github.com/user-attachments/assets/c4d5aeb9-6e1a-425e-ab5f-3875788b2bfc" />  


## Discovery Vulnerability
Using the command below will show the services running on the target along with their ports and versions.  
* `sudo nmap -A 10.0.5.31 --dns-servers 10.0.5.22`  
<img width="900" height="543" alt="image" src="https://github.com/user-attachments/assets/359dd317-9f64-4c84-922d-6b477260e284" />


### Services
* Apache httpd 2.4.52 (Port 80)


## Foothold
 Using the command below I was able to find the hidden web pages.  
* `dirb http://10.0.5.28`  
<img width="554" height="402" alt="image" src="https://github.com/user-attachments/assets/2df6cf55-7cdd-47af-a626-02c74ecafe45" />  

### Accessing phpmyadmin page
After accessing the original page http://10.0.5.28, I realized that the image said shall not pass. I tried this as a password on the phpmyadmin page to which I then had access to the page.  

<img width="496" height="362" alt="image" src="https://github.com/user-attachments/assets/a7686acc-b3e8-4dc6-a9f7-817f15dab011" />   

### Finding root hash
Going into the mysql database then accessing the users I was able to edit information about the users. This included the root user.  
<img width="671" height="606" alt="image" src="https://github.com/user-attachments/assets/d157c67b-4d79-4498-a34b-a564d7c7669a" />  

After going into edit mode on the root account I found a hash under authentication string.  
<img width="860" height="233" alt="image" src="https://github.com/user-attachments/assets/b79dabc3-db42-4df5-9c28-f3c78a176bb2" />

### Cracking root hash
To crack the hash I started by trying a website to see if it was a known password. This saved me a little time rather than using hashcat.  
<img width="684" height="314" alt="image" src="https://github.com/user-attachments/assets/ea4e955b-618e-4a02-bf7f-643a0f992483" />  

### Finding exploit
With a simple google search I found that a popular ID for searchsploit with phpmyadmin was 50457. As you can see in the screenshot below I used this to get file for exploiting.  
<img width="518" height="148" alt="image" src="https://github.com/user-attachments/assets/3f802778-62e1-4c6e-a710-81d93f936cf8" />  

### Access to the target
In the screenshot below you can see the commands used for the backdoor exploit.  
<img width="1242" height="281" alt="image" src="https://github.com/user-attachments/assets/4dba6598-0aa0-4151-b188-983b08d40603" />  
This gave me access to the target as the default user www-data. As this user I used the following command along with another nc -nlvp [port] terminal running.  
<img width="682" height="49" alt="image" src="https://github.com/user-attachments/assets/9789d5cf-4e1c-42f8-b526-b08608e63259" />  


## Root/Administrative Compromise
Once I was in using the second backdoor I used the following commands to change to the user gandalf.  
<img width="250" height="126" alt="image" src="https://github.com/user-attachments/assets/a1dcef12-5139-4d15-8e5a-dc42e0e5a82c" />


### User Flag
I was able to go to the /home/gandalf directory at this point which held the user flag.  
<img width="332" height="258" alt="image" src="https://github.com/user-attachments/assets/a1a5cd0a-1516-427c-9ca3-0f14fc412b4f" />  


### Root Flag
Using the `sudo -i` command I was able to obtain root access. This gave me the root flag.  
<img width="359" height="163" alt="image" src="https://github.com/user-attachments/assets/769f21a7-b7dc-4aee-9cc4-35f778126c16" />  



## Reflection
### Lab 10.1
For this lab we experimented with suid and world writeable hunting techniques.  
*suid  
From my understanding Set User ID is a permission setting in linux that allows you to execute files with the owners privilege. This can be useful for elevating your privilege on a target system (ethical testing environments only!!!).  
*World writable hunting techniques  
Using the following command you can search the system for a specific filename or directory.  
`find / -type f -perm /o+w 2>/dev/null | grep "what_you_are_searching_for_here"`

### Lab 10.2
For this lab we exploited Nancurinir by using password cracking skills and reverse shells.