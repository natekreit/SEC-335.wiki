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


## Reflections
### Lab 5.1
This lab was helpful to better understand password cracking. Now I feel confident that if someone asked me to break into their server with the right contract and ethics involved I would understand the basics of it and be able to attempt ethically hacking into and elevating privilege.