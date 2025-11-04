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


## Reflection
I need to do this.