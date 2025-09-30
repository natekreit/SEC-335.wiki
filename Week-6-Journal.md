[Back to Landing Page](https://github.com/natekreit/SEC-335/wiki/Landing-Page)
# Week 6 Topics
* Password Cracking

## Password cracking
### Summary
Password cracking is more about knowing the important programs to use and how to get the results fastest. Brute forcing takes time and if not done efficiently can take a much longer amount of time to complete.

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
### Lab 6.0
In this lab I encrypted the word "hi" using md5 hashing and sha256. The point of this lab was to understand that simple passwords even when converted into hashes can be included in known hashes lists. I copy and pasted the hashes I created and immediately the text which I used "hi" was in the top hits of my browser. This lab was to show the importance of salting hashes.

### Lab 6.1
