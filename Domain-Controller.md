# Domain Controller
* All of the following commands are meant to be used in PowerShell

## Install ADDS

`Install-WindowsFeature –Name AD-Domain-Services –IncludeManagementTools`

`Install-ADDSForest -DomainName "example.com"`

## Install DNS

`Install-WindowsFeature DNS -IncludeManagementTools`

## Install DHCP

`Install-WindowsFeature DHCP -IncludeManagementTools`

`Add-DHCPServerv4Scope -Name “Scope” -StartRange IP -EndRange IP -SubnetMask 255.255.255.0 -State Active`

`Set-DHCPServerv4OptionValue -DnsDomain example.com -DnsServer IP -Router IP`

## Enable Remote Desktop

`Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0`

`Enable-NetFirewallRule -DisplayGroup "Remote Desktop"`

## Install ADCS

`Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools`

`Install-ADcsCertificationAuthority –Credential (Get-Credential) -CAType EnterpriseRootCA –CACommonName “example” –CryptoProviderName “RSA#Microsoft Software Key Storage Provider” -KeyLength 2048`

