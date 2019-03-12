# Linux
Execute the following command from the root of the repository.
```shell
$ cd listof
$ openssl req -x509 -newkey rsa:4096 -nodes -out ./nginx/config/cert.pem -keyout ./nginx/config/key.pem -days 365
```
You will be prompted a couple of questions which you can answer following this example:
```
Country Name (2 letter code) [AU]:CN
State or Province Name (full name) [Some-State]:Shanghai
Locality Name (eg, city) []:Shanghai
Organization Name (eg, company) [Internet Widgits Pty Ltd]:ListOf
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:localhost
Email Address []:
```

# Windows Powershell
Execute the following command to create the certificate in your local computer store.
```
> cd listof
> New-SelfSignedCertificate -DnsName "localhost" -CertStoreLocation "cert:\LocalMachine\My"
```
It should return something like this
```
PSParentPath: Microsoft.PowerShell.Security\Certificate::LocalMachine\my
Thumbprint                                Subject
----------                                -------
01D3687556680668E9DFBC477A8D8FFA6BB15A4B  CN=localhost
```

Add a password, change the parameters `MyPassword` with a password of your choice in the command below.
```
> $pass = ConvertTo-SecureString -String MyPassword -Force -AsPlainText
```

Export the certificate in your current folder, change the `<Thumbprint>` placeholder by the certificate Id generated in the first step above.
```
> Export-PfxCertificate -Cert Cert:\LocalMachine\My\<Thumbprint> -FilePath my-localhost-certif.pfx -Password $pass
```
