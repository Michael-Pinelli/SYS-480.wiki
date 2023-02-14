# LDAP and SSO

## Organizational Units
* Open Server Manager > Tools > Active Directory Users and Computers
* Right click on your local domain > New > Organizational Unit

![image](https://user-images.githubusercontent.com/71085832/218883234-ed331774-a031-44b7-a934-1ceb523f1df9.png)

* Enter the name and press OK
* Do the same for the sub OU and call it Accounts
* Make a sub OU in Accounts for ServiceAccounts
* Within Accounts make a new group for vcenter-admins
* Make sure to add tour -adm account to this group
* Within ServiceAccounts make a new user with a non-expiring password for vcenterldap
![image](https://user-images.githubusercontent.com/71085832/218883729-aa82b2b6-e7fd-4f3e-9430-3a6d3a0dfb67.png)

## Installing Certificate Authority
* Install 
