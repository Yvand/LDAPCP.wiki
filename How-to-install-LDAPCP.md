- Download [latest release of LDAPCP.wsp](https://github.com/Yvand/LDAPCP/releases).
- Install and deploy the solution (that will automatically activate the "LDAPCP" farm-scoped feature):
```powershell
Add-SPSolution -LiteralPath "PATH TO WSP FILE"
Install-SPSolution -Identity "LDAPCP.wsp" -GACDeployment
```
- At this point claim provider is inactive and it must be associated to an SPTrustedIdentityTokenIssuer to work:
```powershell
$trust = Get-SPTrustedIdentityTokenIssuer "SPTRUST NAME"
$trust.ClaimProviderName = "LDAPCP"
$trust.Update()
```
