LDAPCP for SharePoint 2013 and 2016
===================
This claims provider queries Active Directory and LDAP servers to enhance people picker with a great search experience in trusted authentication (typically ADFS). It was formerly hosted on [Codeplex](https://ldapcp.codeplex.com/).

![People picker with LDAPCP](https://cloud.githubusercontent.com/assets/8788631/25440961/3b8db40a-2aa1-11e7-9070-aee808950f38.PNG)

Features
-------------
- Easy to configure with administration pages added in Central administration > Security. 
- Queries multiple servers in parallel (multi-threaded connections). 
- Populates properties (e.g. email, SIP, display name) upon permission creation. 
- Supports rehydration for provider-hosted add-ins. 
- Supports dynamics tokens "{domain}" and "{fqdn}" to add domain information on permissions to create. 
- Implements SharePoint logging infrastructure and logs messages in Area/Product "LDAPCP". 
- Ensures thread safety. 
- Implements augmentation to add group membership to security tokens.

Customization capabilities
-------------
- Customize list of claim types, and their mapping with LDAP objects. 
- Enable/disable augmentation globally or per LDAP connection. 
- Customize display of permissions. 
- Customize LDAP filter per claim type, e.g. to only return users member of a specific security group. 
- Set a keyword to bypass LDAP lookup. e.g. input "extuser:partner@contoso.com" directly creates permission "partner@contoso.com" on claim type set for this. 
- Set a prefix to add to LDAP results, e.g. add "domain\" to groups returned by LDAP. 
- Hide disabled users and distribution lists. 
- Developers can easily do a lot more by inheriting base class.

Important - Limitations
-------------
Due to limitations of SharePoint API, do not associate LDAPCP with more than 1 SPTrustedIdentityTokenIssuer. Developers can bypass this limitation by inheriting LDAPCP to create new claims providers (with different names). Read “Developers section” below for further information.

You must manually deploy ldapcp.dll on SharePoint servers that do not have SharePoint service "Microsoft SharePoint Foundation Web Application" started. You can use this PowerShell script:
```powershell
[System.Reflection.Assembly]::Load("System.EnterpriseServices, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a")
$publish = New-Object System.EnterpriseServices.Internal.Publish
$publish.GacInstall("C:\Data\Dev\ldapcp.dll")
```

Claims supported
-------------
LDAPCP has a default mapping between claim types and LDAP attributes, but this can be customized in “Claims table” page available in Central Administration/Security.

Default list:

| Claim type                                                                 | LDAP attribute name        | LDAP object class |
|----------------------------------------------------------------------------|----------------------------|-------------------|
| http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress         | mail                       | user              |
| http://schemas.microsoft.com/ws/2008/06/identity/claims/windowsaccountname | sAMAccountName             | user              |
| http://schemas.xmlsoap.org/ws/2005/05/identity/claims/upn                  | userPrincipalName          | user              |
| http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname            | givenName                  | user              |
| http://schemas.xmlsoap.org/ws/2005/05/identity/claims/locality             | physicalDeliveryOfficeName | user              |
| http://schemas.microsoft.com/ws/2008/06/identity/claims/role               | sAMAccountName             | group             |
| linked to identity claim                                                   | displayName                | user              |
| linked to identity claim                                                   | cn                         | user              |
| linked to identity claim                                                   | sn                         | user              |

None of the claim types above is mandatory in the SPTrust, but the identity claim must either be one of them, or added through LDAPCP admin pages.

To enhance search experience, LDAPCP also queries user input against common LDAP attributes such as the display name (displayName) and the common name (cn).
