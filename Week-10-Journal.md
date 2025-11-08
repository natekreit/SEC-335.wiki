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
After accessing the original page http://10.0.5.28, I realized that the image said shall not pass. I tried this as a password on the phpmyadmin page to which I then had access to the page.

### Hashcat crack  


## Root/Administrative Compromise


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