# Week 1
## Added to [ESXi Install](https://github.com/Michael-Pinelli/SEC-480/wiki/ESXi-Install)
* Go "Remote Control" > "IKVM/HTML 5"
* Select USB as the boot drive
* Continue > Accept and Continue
* Select SSD for ESXi install drive
* US Default > Set Password > Install > Reboot
* Once rebooted into ESXi 
* F2 > Enter Password > "Configure Management Network" > "Network Adapters" > Deselect "Disconnected" > Select "Connected" > "OK" > Esc > Yes to apply changes
* Can now browse to ESXi IP

## Added to [ISOs and Networking](https://github.com/Michael-Pinelli/SEC-480/wiki/ISOs-and-Networking)
### Create Datastore
* In ESXi > Left Panel > Storage > New Datastore 
* Create new VMFS datastore > Name datastore and select drive > Next > Finish
* Create a new folder for ISOs in datastore2
* Download ISOs from simplehttpserver

### Networking
* Left Panel > Networking > Virtual Switches > Name the switch > Delete uplink 1 > Add
* Left Panel > Networking > Port Groups > Add Port Group > Name it > VLAN ID > Select Virtual Switch > Add

