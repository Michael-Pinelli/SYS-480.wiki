# PowerCLI and Ansible

## Install Ansible and Powershell
`sudo apt install sshpass python3-paramiko git -y`

`sudo apt-add-repository ppa:ansible/ansible -y`

`sudo apt update -y`

`sudo apt install ansible -y`
* Edit the /etc/ansible/ansible.cfg and add
```
[defaults]
host_key_checking = false
```
* If you do not have the snap package installed, install it via: `sudo apt-get install snap snapd -y`

`sudo snap install powershell --classic`
* To access powershell enter the following command: `pwsh`

## Installing PowerCLI
* All of the following commands are meant to be used in a powershell shell

`Install-Module VMware.PowerCLI -Scope CurrentUser`
* Select Yes to all

`Set-PowerCLIConfiguration -InvalidCertificateAction Ignore`
* Select Yes to all

* To get rid of the message to join VMware CEIP enter: `Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false`
* Select Yes to all

## Using Power CLI
* All of the following commands are meant to be used in a powershell shell

### Connecting to vcenter
`$vcenter="vcenter.DOMAIN_NAME.local"`

`Connect-VIServer -Server $vcenter`

### Creating Base VMs
* List Vms

`Get-VM`

`$vm = Get-VM -Name dc1`

`$snapshot = Get-Snapshot -VM $vm -Name "Base"`

`$vmhost = Get-VMHost -Name "NAME"`

`$ds = Get-DataStore -Name "datastore2 -super13"`
* Create linked clone

`$linkedClone = "{0}.linked" -f $vm.name`

`$linkedvm = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds`

`$newVM = New-VM -Name "server.2019.gui.base" -VM $linkedvm -VMHost $vmhost -Datastore $ds`

`$newVM | New-Snapshot -Name "Base"`

`$linkedVM | Remove-VM`