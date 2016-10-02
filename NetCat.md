## Netcat

When a computer is compromised, it is best to leave the RAM alone and not do anything that could overwrite any information that could help you learn what happened to the computer.  With that in mind a lot of people may be wondering, "What can I do to investigate, if I can't even run commands on the computer?"  The answer is simple: NETCAT.

This little tool is essentially instant messaging, but allows a more secure communication.  It uses TCP/IP and allows for commands to be run from the victim computer to your forensic workstation.  On your workstation simply enter into the command 
line:

> > _ncat -v -l -p PORT > textfile.txt_  

PORT is the whatever port you want to listen on. The > sign will write all information received on that port to a text file named textfile.txt. Then on the infected computer enter into the command line: 

> > _command | ncat IPADDRES PORT_

Use the IP address of your forensic station and the port number you chose.  Command is the windows command that you want to run. 

After entering all that, Netcat will send the information that you would have received on your victim computer over to the forensic workstation and write it into the text file.  This allows you to get the information you need, and limits what is written on the victim computer, thus limiting how much data is changed on that computer. 

There are other reasons to use Netcat, but I've found that to be the most useful.

**DO NOT** simply connect to the infected computer to transfer data, as that may infect a new host. Netcat allows for the connection but will only allow for one command to be run at a time, which makes it secure and safe from infection since the virus or malware won't be able to do everything it needs in order to infect a computer over this connection.
