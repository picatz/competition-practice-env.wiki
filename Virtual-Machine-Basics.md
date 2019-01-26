## Connecting to the Boxes
This guide will walk you through connecting to the virtual machines hosted on your respective team infrastructure and give you some basic navigation techniques to help you navigate and configure the virtual machine environments. 

![SSH into the CentOS box screenshot](https://i.imgur.com/XYfI9md.png)

Note: If you don't know how to get to the GCP Compute Engine page read the wiki on [getting connected to cloud resources](https://github.com/picatz/competition-practice-env/wiki/Connecting-to-Cloud-Resources) before continuing here.

Once you SSH or RDP into the appropriate resource you use bash commands to navigate Linux systems in a bash shell or use a version of MS-DOS in Windows cmd prompt and/or PowerShell in a PowerShell command shell.

## Common Bash Commands
| COMMAND | DESCRIPTION|
| --- | --- |
|**cd [** _directory_ **]**  | change directory |
| **ls -la** | view directory contently |
|**touch [** _file_ **]** | create a file |
|**vim [** _file_ **]** | edit a file with vim, a text editor |

We've collected some resources to get you started if you're not familiar with the command line yet: <br>
[Learn about the Command Line using Codecademy](https://www.codecademy.com/courses/learn-the-command-line/lessons/environment/exercises/bash-profile) <br>
[GitHub Guide](https://github.com/Idnan/bash-guide) <br>
[Learn How to Use Vim](https://www.engadget.com/2012/07/10/vim-how-to/) <br>
[Vim Adventures: A Vim Tutorial Game](https://vim-adventures.com/)

## Package Managers
Sometimes you need tools that are not yet installed on the box. Linux operating systems come with package managers that help manage and track software package installation, configuration, upgrades, and removals. Examples of common packages include vsftpd for ftp services, nginx for https/http services, nmap for scanning services, sshd for ssh services, etc.

Check out [**_Package Management Basics: apt, yum, dnf, pkg_** from DigitalOcean](https://www.digitalocean.com/community/tutorials/package-management-basics-apt-yum-dnf-pkg) to learn more.

Different operating systems use different package managers:

| OPERATING SYSTEM | Package Manager |
| --- | --- |
| Ubuntu | apt, apt-cache, apt-get, dpkg |
| Debian | apt, apt-cache, apt-get, dpkg |
| CentOS | yum |

### Upgrading package lists
Its a good idea to update package lists after installing a new operating system, and before installing new services to check for the latest versions of software packages.

| OPERATING SYSTEM | UPDATE PACKAGE LISTS COMMAND |
| --- | --- |
| Debian/Ubuntu | sudo apt-get update |
| CentOS | sudo yum check-update |
| Fedora | dnf check-update |

### Update installed packages
Next, we'll update already installed packages on the machine is up to date. 

| OPERATING SYSTEM | UPGRADE PACKAGE LISTS COMMAND |
| --- | --- |
| Debian / Ubuntu | sudo apt-get upgrade |
| CentOS | sudo yum upgrade |
| Fedora | dnf upgrade |


### Search for an official package
If you'd like to search for a specific package use these commands.

| OPERATING SYSTEM | COMMAND |
| --- | --- |
| Debian / Ubuntu| apt search search_string |
| CentOS | yum search search_string |

### Learn more about an official package
Sometimes, you'll want to know more about a package before installing by retrieving details from the package manager.

| OPERATING SYSTEM | COMMAND |
| --- | --- |
| Debian / Ubuntu | apt show package | 
| CentOS | yum info package |
|  | yum deplist package |

### Install an official package
Once you'e found the right package, you can install it, as well as any other dependencies. Dependencies are additional packages required for a software package to run.

| OPERATING SYSTEM | COMMAND |
| --- | --- |
| Debian / Ubuntu | sudo apt-get install package | 
| CentOS | sudo yum install package |

### Install the unofficial package manager
You'll find that sometimes the package manager doesn't have the software you are looking for officially packaged, but the vendor or the developer has is available for download elsewhere. You can use `curl` or the web browser to download them to the virtual machine's local filesystem and then use the package manager to install the software package.

| OPERATING SYSTEM | COMMAND | NOTES |
| --- | --- | --- |
| Debian / Ubuntu | sudo dpkg -i package.deb | |
|  | sudo apt-get install -y gdebi && sudo gdebi package.deb | Installs and uses `gdebi` to install `package.deb` and retrieve any missing dependencies. |
| CentOS | sudo yum install package.rpm | |

### Uninstall an official package
If you would like to remove a package from the virtual machine use the following commands.

| OPERATING SYSTEM | COMMAND | NOTES |
| --- | --- | --- |
| Debian / Ubuntu | sudo apt-get remove package | |
| | sudo apt remove package | |
| | sudo apt-get autoremove | Removes unneeded packages. |
| CentOS | sudo yum remove package | |

### What's the deal with **apt** and **apt-get**?
`apt` and `apt-get` are very similar. `apt-get` predates `apt` and is considered for "back-end" use as well as generally supports APT-based tools. The APT-GET manpage reads, "the apt command is meant to be pleasant for end users and does not need to be backward compatible like apt-get(8)." For more information read these answers from the [AskUbuntu knowledgebase](https://askubuntu.com/questions/445384/what-is-the-difference-between-apt-and-apt-get) or see the [APT-GET man page](http://manpages.ubuntu.com/manpages/cosmic/en/man8/apt.8.html).

DigitalOcean recommends, "If you are using package management commands inside a script or a shell pipeline, it's a good idea to stick with `apt-get` and `apt-cache`.".

***

[Return to Wiki Home](https://github.com/picatz/competition-practice-env/wiki/Information-Assurance-Student-Association-Wiki/_edit)
