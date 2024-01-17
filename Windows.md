# Windows Tools and Links

## Windows CMD Commands Cheat Sheet from:
https://serverspace.us/support/help/windows-cmd-commands-cheat-sheet/

### Files and Folders Management

COPY - Copies files to another location
DIR – Displays files and folders in the current directory
DEL or ERASE - Deletes files
EDIT - Starts file editor
CD - Changes directory
EXPAND - Decompresses compressed files
FC - Compares files and shows the differences between them
FIND - Finds a text string in the file
MD or MAKEDIR - Creates a folder
MOVE - Moves files from one folder to another
PRINT - Prints out the text file contents
RD or RMDIR - Deletes a folder
REN or RENAME - Renames a file or folder
REPLACE - Replaces files in one directory with files of the same name in another directory (overwrite)
ROBOCOPY - Uses an advanced tool to copy files and directories
TREE - Shows directory structure of a disk or folder
TYPE - Displays the contents of text files
OPENFILES – Manages opened local or network files
XCOPY - Copies files and directory trees

### Applications and Processes

SCHTASKS - Executes a command or start a scheduled application (Task Scheduler)
SHUTDOWN - Shutdowns or reboots your computer
TASKLIST - Lists the tasks being performed
TASKKILL - Stops or halts a task (to stop a task you use a PID which you can find out from TASKLIST)
REG – Starts registry editor
RUNAS - Launches the task as another user

### Disks Management

CHKDISK - Checks disk and shows statistics
DEFRAG – Starts disk defragmentation
CHKNTFS - Displays or changes execution of disk check at boot
COMPACT - Displays and change the compression of files in NTFS partitions
CONVERT - Converts FAT disk volume to NTFS
DISKPART - Displays and adjusts disk partition properties
FORMAT - Formats the disk
FSUTIL - Displays and configures file system properties
LABEL - Creates, changes, or deletes a disk volume label
RECOVER - Recovers data from a bad or damaged disk
VOL - Displays volume label and serial number for the disk

### System Information

DATE - Outputs or sets the current date
TIME - Displays or sets the system time
DRIVERQUERY - Displays the current state and properties of the device driver
HOSTNAME - Displays name of the computer
SYSTEMINFO - Shows configuration information about your computer
VER - Allows you to view the Windows version
GPRESULT – Displays current applied group policies (RSoP)
GPUPDATE – Updates group policies

### Network

IPCONFIG - Shows information about network interfaces
PING – Sends ICMP requests to the target host, checks host availability
TRACERT - Finds the path for packets traveling over the network
NSLOOKUP - Finds IP address by resource name
ROUTE - Displays network route tables
ARP- Shows a table with IP addresses converted into physical addresses
NETSH – Starts is a network settings control program
GETMAC - Shows the MAC address of the network adapter
TFTP – Starts TFTP client in console

### Command Line Setup

CLS - Clears screen
CMD - Displays another command prompt
COLOR - Sets the text and background color
PROMPT - Changes the command line prompt
TITLE - Assigns a title for the current session
HELP – Launches CMD help
EXIT - Exits the command line

--------------------------------------------------------------
## Command Line Cheat Sheet from:
https://www.stationx.net/windows-command-line-cheat-sheet/

Directory Navigation

<img width="398" alt="image" src="https://github.com/champccdc/2024/assets/90421152/65ee8fff-444a-4f80-abe0-bf331450f767">

<img width="398" alt="image" src="https://github.com/champccdc/2024/assets/90421152/da3172e1-aa81-43a3-8b19-8a67da1ee878">

<img width="400" alt="image" src="https://github.com/champccdc/2024/assets/90421152/7706a8c9-f8bd-471d-9212-d347fb2a4646">





--------------------------------------------------------------


## Windows Forensic Artifact List:
https://github.com/Psmths/windows-forensic-artifacts#types-of-windows-artifacts

--------------------------------------------------------------

## GlassWire/SniffNet

GlassWire is a fairly easy to use application that offers basic functionality at the free tier, and will take some pressure off of anyone who’s using the network monitoring software (where applicable)

https://www.glasswire.com/download/?utm_source=googleads&utm_medium=paid_search&utm_campaign=Search-US-SKAG&utm_content=&utm_term=glasswire&gad_source=1&gclid=CjwKCAiAkp6tBhB5EiwANTCx1IrvhM1gFGTpjKrMm1sS1TPjj8OgqTnD9XaOLoTUNXEGP2FyU9xzRBoCdMsQAvD_BwE

SniffNet is similar to GlassWire (but non-paywalled)
SniffNet:
(https://github.com/GyulyVGC/sniffnet) 

---------------------------------------------------------------

## Possible script for windows hardening 

https://gist.github.com/mackwage/08604751462126599d7e52f233490efe

https://github.com/Cloudneeti/os-harderning-scripts/blob/master/WindowsServer2019/CIS_Benchmark_WindowsServer2019_v100.ps1

---------------------------------------------------------------

## Sysinternals Suite:

The Sysinternals suite is a toolset that is helpful when threat hunting, monitoring device integrity, and finding diagnostics on Windows devices. These tools may come in handy during competition.

Being familiar with these tools offers another way for us to examine the Windows environment without relying on local tools such as Task Manager or Task Scheduler.

Sysinternals Suite (And a link to download): 
https://learn.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite

Autoruns:
https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns

Process Explorer: 
https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer

VMMap: 
https://learn.microsoft.com/en-us/sysinternals/downloads/vmmap

--------------------------------------------------------

## Free, Host-based SOC option: 
https://www.glasswire.com/?utm_source=googleads&utm_medium=paid_search&utm_campaign=Search-US-SKAG&utm_term=personal-firewall-software&utm_source=googleads&utm_medium=paid_search&utm_campaign=Search-US-SKAG&utm_content=&utm_term=glasswire&gad_source=1&gclid=CjwKCAiAqY6tBhAtEiwAHeRopTAV0T8Tq1D2JUIvT0z97V85qmjpF6c8j2ZfSfcg2utvniJuSOBsNhoC9KAQAvD_BwE

-------------------------------------------------------------

## Robocopy:



https://adamtheautomator.com/robocopy