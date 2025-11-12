[Back to Landing Page](https://github.com/natekreit/SEC-335/wiki/Landing-Page)
# Week 11 Journal

### Finding possible exploits
This search gave me all the possible exploits to use.  
<img width="774" height="151" alt="image" src="https://github.com/user-attachments/assets/1807edbe-8b05-4c71-a682-0e1c70c18caf" />  

### CVE Finding the version  
The version or the phpmyadmin was found when logged into the website.  
<img width="260" height="216" alt="image" src="https://github.com/user-attachments/assets/32bce5b1-a70f-486d-b7b6-388246eec74b" />  

With a quick google search I found the correct CVE number to search for.  
<img width="533" height="295" alt="image" src="https://github.com/user-attachments/assets/1b181c29-6ab3-418d-98da-f07fdb8995b5" />  

### Finding the Exploit  
This command confirmed this is a working exploit for the version of phpmyadmin running.  
<img width="878" height="64" alt="image" src="https://github.com/user-attachments/assets/ba962eb9-16df-47b3-bfca-5fde49a435b1" />  

### Using Metasploit
Open msfconsole and use the right exploit. In this case I searched for it above.  
<img width="644" height="589" alt="image" src="https://github.com/user-attachments/assets/f9c4ffcc-8b60-48b3-9797-dc1fd3935b6f" />  


I then displayed the options for the exploit to see what I needed to change/update.  
<img width="683" height="430" alt="image" src="https://github.com/user-attachments/assets/a6a88231-5428-46b1-aac6-adec106860de" />  

As you can see below I set the PASSWORD and RHOSTS values so that the exploit could be run.  
<img width="661" height="68" alt="image" src="https://github.com/user-attachments/assets/bf5866c7-3244-4470-9f99-10dc765286ec" />  

### Running the exploit
I then ran the exploit and it looked like the following:  
<img width="683" height="124" alt="image" src="https://github.com/user-attachments/assets/be87f999-b7a0-4f2f-8214-5f02e3345bea" />  

I then double checked to make sure the session was running.  
<img width="336" height="57" alt="image" src="https://github.com/user-attachments/assets/97927b4f-0d2b-4329-a7c5-f4ae1ac21732" />  

### Obtaining root access
I spawned a more interactive shell so I was able to use the `su` command.  
<img width="492" height="226" alt="image" src="https://github.com/user-attachments/assets/50cc40c1-ef7e-4ead-92e0-8b2b2a52dfbc" />  

I used the following commands to obtain the user-flag.txt.  
<img width="320" height="86" alt="image" src="https://github.com/user-attachments/assets/5afef173-15b4-4b80-87ba-e071713c308c" />  

I used the following commands to obtain the root-flag.txt.  
<img width="320" height="86" alt="image" src="https://github.com/user-attachments/assets/75770556-f131-4852-b989-d20b3870115d" />  


## Reflection
I have found that the main difference in using metasploit over hand crafted exploits is that I am saving time when using metasploit. On the other hand I feel like I am learning more when I use the hand crafted exploits.