The first step in running Gh0stHunt is to run thru the Setup Menu. The Setup Menu can be accessed by selecting option "1" from the Main Menu. The setup menu will allow you to run thru the entire setup or run thru each part of the setup individually. The setup options include:  

[1] : Run Full Setup  
[2] : Setup Execution Policy  
[3] : Setup Working Directory  
[4] : Setup Trusted Hosts Information  
[5] : Gather Host Information  
[6] : Gather Credentials  
[7] : Gather IOC Information  
[8] : Setup Domain Info  
[M] : Return to the Main Menu  
[Q] : Exit the Program    

The program starts by checking the execution Policy. It will then prompt you to setup the working directory.  

Gh0stHunt will check for you current working directory then ask you if you want to setup that location as the working directory. This is a 'yes or no' question. If you answer 'no', then you will be prompted to enter the location that you want to work from and save your output files.

****Do you want to save your work in the current working directory @ 'D:\tbar317\Gh0stHunt'?    ****
**yes**

**The Working Directory is set @ D:\tbar317\Gh0stHunt**

**Please hit enter to continue**

When you setup the working directory, don't put quotes around the path. The working directory will be where all of your files output to csv are stored and also where the program looks for any files you may need to input into Gh0stHunt.  



When setting the trusted hosts information, you can specify what IP addresses with which you want to allow WinRM communication. Be careful on this choice or you could allow your system to be compromised. You can use the * as wildcard if you want (i.e. 192.168.131.*) will work in place of 192.168.131.0/24. 

When setting the host information, you can specify whether to load the hosts from a host file or use Gh0sthunt to discover your hosts. If you allow Gh0sthunt to run host discovery then it will only discover hosts that it can actively ping. I plan to add a port scanning function in future releases. The file you load needs to be in the working directory and can have any name you want. If you run the host discovery, then the hosts file will be saved in the working directory as remote_hosts.txt. 

You will also need to input the IP for the domain controller. If you fail to input the IP for the domain controller, the program will not error out; you simply will not be able to run anything in the "Domain Enumeration" menu.

When setting the credentials, you must provide a short name for the domain, administrative username and the administrator's password.  

When setting the IOC files, you can set any number of the IOC files or all of them. I recommend creating all the IOC files in your working directory and loading them even if they are empty. Each time you discover a new IOC and add that IOC to the appropriate IOC file, you need to reload the files via the setup menu.





