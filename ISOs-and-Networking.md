# ISOs and Networking

## Create Datastore
* In ESXi > Left Panel > Storage > New Datastore 
* Create new VMFS datastore > Name datastore and select drive > Next > Finish
* Create a new folder for ISOs in datastore2
* Download ISOs from simplehttpserver

## Networking
* Left Panel > Networking > Virtual Switches > Name the switch > Delete uplink 1 > Add
* Left Panel > Networking > Port Groups > Add Port Group > Name it > VLAN ID > Select Virtual Switch > Add
