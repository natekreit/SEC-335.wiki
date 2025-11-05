[Back to Landing Page](https://github.com/natekreit/SEC-335/wiki/Landing-Page)
# Week 10 Journal
## Target IP addresses

## Discovery Vulnerability


### Services



## Foothold
 



### Hashcat crack  


## Root/Administrative Compromise


### Root Flag


### User Flag




## Reflection
### Lab 10.1
For this lab we experimented with suid and world writeable hunting techniques.  
*suid  
From my understanding Set User ID is a permission setting in linux that allows you to execute files with the owners privilege. This can be useful for elevating your privilege on a target system (ethical testing environments only!!!).  
*World writable hunting techniques  
Using the following command you can search the system for a specific filename or directory.  
`find / -type f -perm /o+w 2>/dev/null | grep "what_you_are_searching_for_here"`