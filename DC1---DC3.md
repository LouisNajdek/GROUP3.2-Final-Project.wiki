Due to an error, we have DC3 instead of DC2


***
## Configurations

Open network configurations through `sconfig` 

Change the hostname to dc1/dc3

IPv4 Address to: 172.16.1.12 for dc1 and 172.16.1.13 for dc3

Primary DNS server is itself
***
## Installation/Setup for DC1
Install ADDS with Powershell with the following command:

`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`

Install the domain forest with the following command

`Install-ADDSForest -DomainName final.local`

Domain is created with the name "final.local"

## Installation/Setup for DC3

Install ADDS with Powershell: \
`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` \
Now, set the dns server as dc1, 172.16.1.12 

Within powershell: \
`Install-ADDSDomainController -DomainName "final.local" -Credential $(Get-Credential)` _Sign in as a domain admin account_

dc3 is now acting as a backup domain controller. On systems in the LAN set primary DNS to dc1 and secondary to dc2.

