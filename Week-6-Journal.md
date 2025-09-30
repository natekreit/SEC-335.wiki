[Back to Landing Page](https://github.com/natekreit/SEC-335/wiki/Landing-Page)
# Week 6 Topics
* Password Cracking\
* Hashes

## Password cracking
### Summary
Password cracking is more about knowing the important programs to use and how to get the results fastest. Brute forcing takes time and if not done efficiently can take a much longer amount of time to complete.


### Examples  
Passwords from previous lab:  
* cewl -d 1 [http://website] -w [output file]  
Command above used to pull potentially important words from a website.

* rsmangler --file [file name] -x [max length] -m [min length] -l -s -e -i -p -u -a --output [output file]  
Command above used to create a file with more likely passwords.

* hydra -l [username] -P [passwords file] -s [port] -f [ip address] http-get /[targeted directory]/  
Command above used to crack passwords to a specified websites directory.

* sudo hydra -l [username] -P [passwords file] [ip address] -t 4 ssh  
Command above used last week but important. Used for password cracking via ssh.  


Commands from week 6 lab:
* tail -n 3 /etc/passwd  
Command used to display the last 3 entries in the passwd file.  

* tail -n 3 /etc/shadow  
Command used to display the last 3 entries in the shadow file.  

* unshadow /etc/passwd /etc/shadow > unshadowed.txt  
* john --wordlist=/path/to/file.txt unshadowed.txt  
* john –show unshadowed.txt  
Commands above used to use John the Ripper (JtR) to crack the hashes and get the password to the users in the files.  

* hashcat -mm 1800 -a 0 -o [output file] unshadowed.txt [password list file]
Command above does the same as the JtR command.


## Hashes
### Summary
Hashes are a way to encrypt a password, file, or any text. There are less secure hashes like md5 and there are more secure hashes like sha512 and sha256. The difference between these is the algorithm used to alter the original file/text. Hashes can be made even more secure when using a method called salting. Salting adds another file to the original to make the password less guessable but not impossible as seen in the lab.

### Examples
* $6$rounds=1000$poPWvLT/CfA/sxS/$lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ/:19143:0:99999:7:::  

The hash is broken into different sections, I used different colors to divide it better visually. But these sections can be recognized by the “$” character. The first section in red displays $6 which is used to display the hashing algorithm used. In this case the algorithm used was sha256. The second section of this hash is the options for the hash algorithm. This can be seen above in blue and is rounds=1000. This option means that the hashing algorithm occurs 1000 times every time hashing the output from the previous time. The third section is the salt as displayed in green. The salt for this specific hash is poPWvLT/CfA/sxS/. The fourth section of the hash is the password. As displayed in orange the password section for this hash is lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ/. The last section gives the number of days for account and password information. This can be seen in yellow, for this specific hash it is :19143:0:99999:7:::.  


## Reflections
### Lab 6.0
In this lab I encrypted the word "hi" using md5 hashing and sha256. The point of this lab was to understand that simple passwords even when converted into hashes can be included in known hashes lists. I copy and pasted the hashes I created and immediately the text which I used "hi" was in the top hits of my browser. This lab was to show the importance of salting hashes.

### Lab 6.1
In this lab we were tasked with cracking the passwords to 3 new accounts. We were tasked with finding the /etc/passwd file and the /etc/shadow file. Copied them over to files on our VMs and attempted to crack the hashes gaining access to the passwords. This task was accomplished in the commands displayed above.

* What do you think about password generators and managers now?