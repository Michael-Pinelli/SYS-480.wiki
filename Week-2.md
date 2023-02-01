# Week 2
## Added to [VyOS](https://github.com/Michael-Pinelli/SEC-480/wiki/VyOS)

## Important
**Remember! Always Commit, Save, then Exit**
* This is all in config mode

## Deleting current hw-id

`delete interfaces ethernet eth0 hw-id`

`delete interfaces ethernet eth1 hw-id`

`commit`

`save`

## Set DHCP and SSH

`set interfaces ethernet eth0 address dhcp`

`set service ssh listen-address 0.0.0.0`


## Set Static IP

`set interfaces ethernet eth0 address IP/MASK`

## Default Gateway

`set protocols static route 0.0.0.0/0 next-hop 192.168.7.250`

## Descriptions

`set interfaces ethernet eth0 description DESCRIPTION`

## DNS/DNS Forwarding

`set system name-server DNS-IP`

`set service dns forwarding listen-address IP`

`set service dns forwarding allow-from IP/MASK`

`set service dns forwarding system`

## NAT

`set nat source rule 10 source address IP/MASK`

`set nat source rule 10 outbound-interface INTERFACE`

`set nat source rule 10 translation address masquerade

`set system host-name HOSTNAME`