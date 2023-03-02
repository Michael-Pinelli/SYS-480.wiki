# Ubuntu Server

## Creating the VM
* Create VM with these settings:

![image](https://user-images.githubusercontent.com/71085832/218916582-959321ef-dac3-42ee-b677-aeb2f1a6b7a3.png)

* Create a named sudo user
* Install OpenSSH Server
* No Server Snaps
* Disable ipv6:
```
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
```
* Execute the following script:
> * If you cannot run script: `sudo chmod u+x SCRIPT_LOCATION`
```
#!/bin/sh
#script to prepare ubuntu desktop vm for cloning
apt-get update
apt-get upgrade -y

#open ssh
apt-get install -y open-vm-tools openssh-server
cat /dev/null > /var/log/wtmp 
cat /dev/null > /var/log/lastlog 
rm -rf /tmp/*
rm -rf /var/tmp/*
rm -f /etc/ssh/ssh_host*
rm -f /etc/udev/rules.d/70-persistent-net.rules
cat <<EOL | sudo tee /etc/rc.local
#!/bin/sh -e
test -f /etc/ssh/ssh_host_dsa_key || dpkg-reconfigure openssh-server
exit 0
EOL
# assumption is that the host is already named
#echo ubuntu > /etc/hostname
apt-get clean
history -c
history -w
chmod +x /etc/rc.local
systemctl stop apt-daily-upgrade.timer
systemctl disable apt-daily-upgrade.timer
systemctl stop apt-daily.timer
systemctl disable apt-daily.timer
sudo apt autoremove -y
#truncate the machine id to avoid duplicate dhcp
echo > /etc/machine-id

echo "remove git repo and then issue a shutdown - h now"
```
* Shutdown, remove CD and take base snapshot

## VM via Script
* Connect to vCenter
* Run the following script:
```
function connectvCenter() {
    $serv = "vcenter.pinelli.local"
    $usr = "michael.pinelli-adm"
    $pass = Read-Host -AsSecureString -Prompt "Please enter your Password" | ConvertFrom-SecureString -AsPlainText
    Connect-VIServer -Server $serv -User $usr -Password $pass
    
options
}

function options() {
    $option = Read-Host -Prompt "Would you like to create a base vm or a linked clone (base/linked)"
    if ($option -eq "base" -or $option -eq "Base") {
        createbasevm
    }elseif ($option -eq "linked" -or $option -eq "Linked"){
        createlinkedclone
    }else {
        Write-Host "Invalid selection, choose again!"
        options
    }
}

function createbasevm() {
    Get-VM
    $cvm = Read-Host -Prompt "Please enter the VM you want to clone (name)"
    $vm = Get-VM -Name $cvm
    $vmhost = Get-VMHost -Name "192.168.7.23"
    $ds = Get-DataStore -Name "datastore2 -super13"
    $snapshot = Get-Snapshot -VM $vm -Name "Base"
    $linkedClone = "{0}.linked" -f $vm.Name
    $vm_name = Read-Host -Prompt "Please enter the new VM's name"
    $linkedVM = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
    $new_vm = New-VM -Name $vm_name -VM $linkedVM -VMHost $vmhost -Datastore $ds
    $new_vm | New-Snapshot -Name "Base"
    $linkedVM | Remove-VM
    Get-VM
}
    
function createlinkedclone() {
    Get-VM
    $cvm = Read-Host -Prompt "Please enter the VM you want to clone (name)"
    $vm = Get-VM -Name $cvm
    $vmhost = Get-VMHost -Name "192.168.7.23"
    $ds = Get-DataStore -Name "datastore2 -super13"
    $snapshot = Get-Snapshot -VM $vm -Name "Base"
    $linkedClone = Read-Host -Prompt "Please enter the new VM's name"
    $linkedVM = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
    $net_vm = Read-Host -Prompt "Please enter the network you want the new VM to be on"
    $linkedVM | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName $net_vm
    Get-VM
}
    
connectvCenter
```