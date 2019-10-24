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

**Do you want to save your work in the current working directory @ 'D:\tbar317\Gh0stHunt'?**   
**yes**

**The Working Directory is set @ D:\tbar317\Gh0stHunt**

**Please hit enter to continue**

When you setup the working directory, don't put quotes around the path. The working directory will be where all of your files output to csv are stored and also where the program looks for any files you may need to input into Gh0stHunt.  

The next step is setting up the trusted hosts information. You can specify what IP addresses with which you want to allow WinRM communication. Be careful on this choice or you could allow your system to be compromised. You can use the * as wildcard if you want (i.e. 192.168.131.*) will work in place of 192.168.131.0/24.   

**Enter a subnet for your IP address range (Example: 172.16.12.0/24)**  
**192.168.131.0/24**

**Checking information on Trusted Hosts...**

**Setting Trusted Host information for Trusted Hosts...**

**Information on Trusted Host is set...**

**Please hit ENTER in to continue.**
  
The next step is setting the host information, you can specify whether to load the hosts from a host file or use Gh0sthunt to discover your hosts. If you allow Gh0sthunt to run host discovery then it will only discover hosts that it can actively ping. The file you load needs to be in the working directory and can have any name you want. If you run the host discovery, then the hosts file will be saved in the working directory as remote_hosts.txt.

**You can load a host file from the current directory or let the system discover it from the subnet provided.**

**Do you want to specify the path to a host file? yes or no**
**yes**

**Host file must be located in D:\tbar317\Gh0stHunt.**

**Hit ENTER to continue.**

**Please enter the name of the host file in D:\tbar317\Gh0stHunt**    
**remote-hosts.txt**

**Setting up a directory in the working directory for each discovered host.**

**Checking if the host directory: 192.168.131.100 exists...**

**The host directory: 192.168.131.100 already exists in your working directory: D:\tbar317\Gh0stHunt**

**Checking if the host directory: 192.168.131.102 exists...**

**The host directory: 192.168.131.102 already exists in your working directory: D:\tbar317\Gh0stHunt**

**Checking if the host directory: 192.168.131.103 exists...**

**The host directory: 192.168.131.103 already exists in your working directory: D:\tbar317\Gh0stHunt**

**Hosts have been identified.**

**Host Directories have been created in D:\tbar317\Gh0stHunt.**

**Please hit ENTER in to continue.**

Gh0sthunt will automatically create a directory named for each host discovered and build those host files in the current working directory. If the host file already exists in the current working directory, then it will tell you the host file already exists and prompts for you to continue.

The next step is to input the IP for the domain controller. If you fail to input the IP for the domain controller, the program will not error out; you simply will not be able to run anything in the "Domain Enumeration" menu.

**Enter the ip address of the target domain controller**
**192.168.131.100**

**Domain Controller at 192.168.131.100 is set.**

**Setting up Credentials to use on the remote host(s)...**   

Next you will load the credentials to connect to the remote hosts. You must provide a short name for the domain, administrative username and the administrator's password. The password will load as a secure string.

**Enter the domain short name**
**TEST2**

**Enter the username to connect to the remote system(s)**   
**gh0sttest.admin**

**Please enter the password to connect to the remote system(s): password**   
  NOTE: your password will be in a secure string.

**User Credentials loaded...**

**Please hit ENTER in to continue.**
 
The last step is to load the IOC files. You can set any number of the IOC files or all of them at this time. If you choose not to load one of the IOC files, the program will not error out. However, you will not be to run the hunt function for that IOC type. I recommend creating all the IOC files in your working directory and loading them even if they are empty. Each time you discover a new IOC and add that IOC to the appropriate IOC file, you need to reload the file for that IOC type via the setup menu.

For each IOC type, you will be asked if you want to load that IOC type. Answer 'yes or no'. If you answer 'yes', you will be prompted for a path to the IOC type. Enter the name of the file holding that IOC type in your working directory. When you hit enter, Gh0sthunt will read the contents of the file and will provide you a count of how many IOCs are being loaded for that IOC type.  

**Verify you put IOC text files in D:\tbar317\Gh0stHunt.**

**Hit ENTER to continue**

**Do you want to enter file IOCs? yes or no**
**yes**
**Please enter a path to your File IOCs:**
**files.txt**
**Loading 26 known file IOCs...**

**Do you want to enter Network Connection IOCs? yes or no**
**yes**
**Please enter a path to your Network Connection IOCs:**
**ips.txt**
**Loading 22 known IP IOCS...**

**Do you want to enter Registry IOCs? yes or no**
**yes**
**Please enter a path to your Registry IOCs:**
**keys.txt**

**Loading 15 known Registry IOCs...**

**Do you want to enter Schedule Task IOCs? yes or no**
**yes**
**Please enter a path to your Scheduled Task IOCs:**
**jobs.txt**

**Loading 1 known Scheduled Task IOC...**

**Do you want to enter Domain IOCs? yes or no**
**yes**
**Please enter a path to your Domain IOCs:**
**domains.txt**

**Loading 67 known Domain IOCs...**

**Do you want to enter Service IOCs? yes or no**
**yes**
**Please enter a path to your Service IOCs:**
**services.txt**

**Loading 1 known Service IOCs...**

**Do you want to enter filesystem hash IOCs? yes or no**
**yes**
**Please enter a path to your Hash IOCs:**
**hashes.txt**

**Loading 1 known Hash IOCs...**

**IOC Information has been set...**

**Hit ENTER to continue.**

You have now completed the setup and are ready to enumerate the remote systems, baseline remote systems or hunt for knonw IOCs.



