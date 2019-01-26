## Connecting to the Boxes
This guide will walk you through connecting to the virtual machines hosted on your respective team infrastructure and give you some basic navigation techniques to help you navigate and configure the virtual machine environments.

Note: If you don't know how to get to the GCP Compute Engine page read the wiki on [getting connected to cloud resources](https://github.com/picatz/competition-practice-env/wiki/Connecting-to-Cloud-Resources) before continuing here.

Once you SSH or RDP into the appropriate resource you use *bash* commands to navigate Linux systems in a bash shell or use a version of MS-DOS in Windows cmd prompt and/or PowerShell in a PowerShell command shell.

## Common Bash Commands
| COMMAND | DESCRIPTION|
| --- | --- |
|**cd [** _directory_ **]**  | change directory [learn more here] |
| **ls -la** | view directory contently [learn more here] |
|**touch [** _file_ **]** | create a file [learn more here]|
|**vim [** _file_ **]** | edit a file with vim, a text editor [learn more here] |

## Installing packages
Sometimes you need tools that are not yet installed on the box. Linux operating systems come with package managers that help manage and track software package installation, configuration, upgrades, and removals. Examples of common packages include vsftpd for ftp services, nginx for https/http services, nmap for scanning services, sshd for ssh services, etc.

Different operating systems use different package managers:

| PKG MGR | OPERATING SYSTEM |
| --- | --- |
| apt | ubuntu|
| yum | centOS |

|COMMAND | DESCRIPTION |
| --- | --- |
|**yum/apt-get install [** _package_ **]** | install a package [learn more here] |
|**yum/apt search [** _package_ **]** | search the apt package manager for a specific package [learn more here]|


