[Back to Landing Page](https://github.com/natekreit/SEC-335/wiki/Landing-Page)
# Week 2 Topics
* Host Discovery and Port Scanning


## Host Discovery and Port Scanning
### Summary
For our port scanning activities we used different ways to find information about host machines by looking for open ports.

### Examples
* ping
* fping
* nmap

## Code used
[portscanner.sh](https://github.com/natekreit/SEC-335/blob/main/portscanner.sh)
I added to the default script we were given to account for IP addresses that were invalid as well as made the table look neater.


## Reflections
### Assignment 2.2 Port Scanning 2
This assignment was very helpful for learning how to scan a host for open ports. I learned how to see what services where running on the different ports with their version. The most difficult part of this lab which was not that hard to begin with was figuring out the remote desktop connection between kali and win10. By using xfreeerdp3 this was possible. The problem I ran into was that it didn't like the input of the "!" character in the password section. Two work arounds for this problem are to put the password in quotes or to change the password.