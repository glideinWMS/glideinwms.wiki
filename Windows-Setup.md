# WSL

## Prerequisites
In Windows Features, enable Virtual Machine Platform and Windows Subsystem for Linux

## Installation
https://learn.microsoft.com/en-us/windows/wsl/install <br>
When installing distributions, install a Red Hat distro (distribution), such as Rocky, Alma, or CentOS from Windows Store.

## Basic Commands
Use the command `wsl` to get into your default distro <br>
To get into wsl on a nondefault distro, use the command `wsl -d <Distro>`, where Distro is distribution name <br>
To find a list of all wsl distros installed on machine, use the command `wsl -l`<br>


## Setup
Enter wsl using the `wsl` command <br>
Installing Kerberos is very similar to installing on any other Linux machine: <br>
`dnf clean all <br>
sudo dnf install krb5-workstation <br>
sudo dnf install fermilab-conf_kerberos`



# VSCode