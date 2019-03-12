# Linux

# Windows Powershell
Create the certificate:
* ``
```
> New-SelfSignedCertificate -DnsName "localhost" -CertStoreLocation "cert:\LocalMachine\My"
```

This returns something like:
```
PSParentPath: Microsoft.PowerShell.Security\Certificate::LocalMachine\my

Thumbprint                                Subject
----------                                -------
01D3687556680668E9DFBC477A8D8FFA6BB15A4B  CN=localhost
```

Add a password, change the parameters `MyPassword` with a password of your choice in the command below:
```
> $pass = ConvertTo-SecureString -String MyPassword -Force -AsPlainText
```

Export the certificate in your current folder, change the `<Thumbprint>` placeholder by the value generated in the first step above:
```
> Export-PfxCertificate -Cert Cert:\LocalMachine\My\<Thumbprint> -FilePath my-localhost-certif.pfx -Password $pass
```
