[Back to Landing Page](https://github.com/natekreit/SEC-335/wiki/Landing-Page)
# Week 5 Topics
* Password guessing


## Password guessing
### Summary
When guessing passwords you need a possible password list to run for brute forcing a password. This may take a while so it is important that your list is as short as possible.

### Examples
* cewl -d 1 [http://website] -w [output file]  
Command above used to pull potentially important words from a website.

* rsmangler --file [file name] -x [max length] -m [min length] -l -s -e -i -p -u -a --output [output file]  
Command above used to create a file with more likely passwords.

* hydra -l [username] -P [passwords file] -s [port] -f [ip address] http-get /[targeted directory]/  
Command above used to crack passwords to a specified websites directory.

* sudo hydra -l [username] -P [passwords file] [ip address] -t 4 ssh  
Command above used last week but important. Used for password cracking via ssh.

* dirb http://[server ip] -r
Command finds directories on a web server.


## Reflections
### Lab 5.1
This lab was helpful to better understand password cracking. Now I feel confident that if someone asked me to break into their server with the right contract and ethics involved I would understand the basics of it and be able to attempt ethically hacking into and elevating privilege.

* Are your own passwords guessable?  
I would like to think my passwords are not guessable because they are so long.

* Are they repeated over multiple systems and services?  
No, I never repeat my passwords across multiple systems to make myself more secure online.

* Are they included in lists such as rockyou?  
I have not found my passwords in any lists.

* How can you improve your password tradecraft?  
I can improve my passwords by making them more random.

* What are you doing right?
Included in all of my passwords I have alphanumeric along with random special characters. This typically makes cracking passwords take longer.