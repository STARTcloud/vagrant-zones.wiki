Overall Project Status Page

- [Status](#status)
  - [Boxes](#Box-Support)
  - [Development Status](#Development-Status)
    - [Security Scans](#Security-Scans)
    - [Linting](#Linting)
    - [Build and Publishing](#Build-and-Publishing)
  - [Functions](#functions)

### Box Support

Collecting status of boxes from [Vagrant Cloud](https://app.vagrantup.com/)

| Box                                                             										     | Version   | OS           | Purpose    | Status
| :---------------------------------------------------------------------------------	     | :------   |:------       | :------    | :------
| [StartCloud/ubuntu2104-server](https://app.vagrantup.com/StartCloud/boxes/ubuntu2104-server)		 |  v0.1.1   | Ubuntu 21.04 | Multi      | Working 
| [StartCloud/ubuntu2104-desktop](https://app.vagrantup.com/StartCloud/boxes/ubuntu2104-desktop)	 |  v0.0.23   | Ubuntu 21.04 | Desktop    | Work in Progress 
| [StartCloud/ubuntu2004-server](https://app.vagrantup.com/StartCloud/boxes/ubuntu2004-server)		 |  v.0.05   | Ubuntu 20.04 | Multi      | Work in Progress 
| [StartCloud/ubuntu2004-desktop](https://app.vagrantup.com/StartCloud/boxes/ubuntu2004-desktop)	 |  v.0.07   | Ubuntu 20.04 | Desktop    | Work in Progress  
| [StartCloud/Alma84-server](https://app.vagrantup.com/StartCloud/boxes/Alma84-server)	    	     |  v.0.03   | Alma 8.4     | Multi      | Work in Progress 
| [StartCloud/omniosr38-server](https://app.vagrantup.com/StartCloud/boxes/omniosr38-server)		 |   v0.1.1  | OmniOS r38 |  Server | Working 


### Development Status
## Linting
[![Ruby-lint](https://github.com/StartCloud/vagrant-zones/actions/workflows/ruby-lint.yml/badge.svg)](https://github.com/StartCloud/vagrant-zones/actions/workflows/ruby-lint.yml)

## Build and Publishing
[![Ruby Gem publish](https://github.com/StartCloud/vagrant-zones/actions/workflows/gem-push.yml/badge.svg)](https://github.com/StartCloud/vagrant-zones/actions/workflows/gem-push.yml)

## Security
[![CodeQL](https://github.com/StartCloud/vagrant-zones/actions/workflows/codeql-analysis.yml/badge.svg)](https://github.com/StartCloud/vagrant-zones/actions/workflows/codeql-analysis.yml)

### Functions
| Function                    | Status
| :----------                 | :-----
| Zone Box format             | Defined
| Emergency Console           | Working
| Check Bhyve support         | Working
| Packaging                   | Working
| Reload                      | Working
| VLANs                       | Working
| Multiple NICs               | Working
| DHCP Address                | Work in Progress
| Multiple Disks              | Working -- Boot Order needs to be fixed
| Start VNC Server            | Working
| Networking                  | Working
| SSH/SSH run                 | Working -- key based only
| Graceful shutdown           | Working
| Halt                        | Working
| Destroy                     | Working
| Packer Support              | Untested -- Needs Go Lang Provider Plugin
| Convert                     | Work in Progress
| Find                        | Work in Progress
| Provision                   | Working
| Booting (UEFI	and BIOS)     | Working
| Port forwarding             | Work in Progress
| Vagrant Cloud Support       | Working -- Types: Zones,Virtualbox(wip)
| Snapshots                   | Take, Delete, List, cron
| Bhyve Zone Support          | Working
| LX Zone Support             | Working
| Shared Folders              | Working -- Rsync, SSHFS, NFS(wip), LOFS(tbd)
| Suspend                     | Not supported by bhyve
| Resume                      | Not supported by bhyve