# Week 4

## Added to [Domain Controller](https://github.com/Michael-Pinelli/SEC-480/wiki/Domain-Controller)
### Install ADCS

`Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools`

`Install-ADcsCertificationAuthority –Credential (Get-Credential) -CAType EnterpriseRootCA –CACommonName “example” –CryptoProviderName “RSA#Microsoft Software Key Storage Provider” -KeyLength 2048`

## Added to [vCenter](https://github.com/Michael-Pinelli/SEC-480/wiki/vCenter)
### Joining Active Directory
* Go to administration > Under single sign on > Configuration > Select identity sources > Active Directory Domain > Join AD

### Active directory over LDAP
* Go to administration > Under single sign on > Configuration > Add > Under type > Active directory over LDAP
* To create the cert, request a new cert using Kerberos template
* Export it and import it to the trusted certs
* Place the exported cert into the cert section for LDAP GUI