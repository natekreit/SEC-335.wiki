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
### Assignment 2.2 Port Scanning 2
This assignment was very helpful for learning how to scan a host for open ports. I learned how to see what services where running on the different ports with their version. The most difficult part of this lab which was not that hard to begin with was figuring out the remote desktop connection between kali and win10. By using xfreeerdp3 this was possible. The problem I ran into was that it didn't like the input of the "!" character in the password section. Two work arounds for this problem are to put the password in quotes or to change the password.