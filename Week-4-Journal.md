[Back to Landing Page](https://github.com/natekreit/SEC-335/wiki/Landing-Page)
# Week 4 Topics
* Active Recon
* Finding OS release
* Building password lists
* SSH protocols


## Active Recon
### Summary
We covered some active recon this week by nmaping the target to find its open ports and the services running on them.

### Examples
* nmap -sV 10.0.5.23


## Finding OS release
### Summary
This portion is important to find vulnerabilities the OS may have. When looking at the OS release it is important to take note of the major and minor versions. This will help you later.

### Examples
* uname -r  
This command will display the OS release of your OS. This command should be used on the target machine once you gain access.


## Building Password lists
### Summary
This can be done by running using the file located at: /usr/share/wordlists/rockyou.txt.gz. This can be important for cracking passwords. 

### Examples
* grep -i [username] /usr/share/wordlists/rockyou.txt > [output file]
* sudo hydra -l [username] -P [file with password list] [target ip] -t 4 ssh


## SSH Protocols
### Summary
Not all machines use the same SSH protocols by default. We had to find a way to enable ssh and get the ssh-rsa protocol onto our host machine so we could connect.

### Examples
* kali-tweaks


## Reflections
For the class activity this week everything was pretty straight forward until we got to the point where we needed to use SSH to connect to the target. We found out by reading the error that the target and host machines ran different SSH protocols so they were unable to connect. The fix to this was to enable on the host machine a protocol that the target was running. This can be done in kali by adding the following two lines to the .ssh/config file: 
* HostkeyAlgorithms +ssh-rsa
* PubkeyAcceptedAlgorithms +ssh-rsa
After this step you must access kali-tweaks > hardening > enable ssh client. This should allow you to connect to the server. Make sure you are using sudo through these steps.