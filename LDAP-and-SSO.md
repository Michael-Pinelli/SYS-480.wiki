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
* All in Powershell

`Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools`

`Install-ADcsCertificationAuthority –Credential (Get-Credential) -CAType EnterpriseRootCA –CACommonName “example” –CryptoProviderName “RSA#Microsoft Software Key Storage Provider” -KeyLength 2048`

* To export the cert on the ubuntu box: `openssl s_client -connect 10.0.17.4:636 -showcerts` and save it

## SSO for vCenter
### Joining AD
* Go to Administration

![image](https://user-images.githubusercontent.com/71085832/218884555-8f58974e-236d-4c62-8a84-1c9acbf9a5d0.png)

* Drop down the Single Sign On tab and select Configuration

![image](https://user-images.githubusercontent.com/71085832/218884750-1eb30f78-2f17-4797-8f1d-ec0ee1ef4afd.png)

* Under Type select Active Directory Domain and select Join AD

![image](https://user-images.githubusercontent.com/71085832/218884924-a7bbe7f1-736b-4582-afd0-2d5f080217c4.png)

* Fill in Domain and Credentials
* Reboot vCenter

### Identity Provider
* Under the same page as the Joining AD section > select Identity Sources and select Add

![image](https://user-images.githubusercontent.com/71085832/218885313-d8e8528a-1717-4786-bc1f-caf9b64bceb6.png)

* Edit the configuration and add the cert

![image](https://user-images.githubusercontent.com/71085832/218885485-79446a59-260c-43ec-9518-39c1e6de3b9d.png)

### Adding a vCenter admin group
* Go to Administration > Single Sign On > Users and Groups > Select Groups > Select Edit

![image](https://user-images.githubusercontent.com/71085832/218885910-cfaeda09-e8e5-4956-9eea-db14310a1886.png)

* Search for your vcenter-admins group with your domain selected

![image](https://user-images.githubusercontent.com/71085832/218886136-eda76f88-ce12-47c7-94db-79dfb2a7fa65.png)
