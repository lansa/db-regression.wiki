The following image lists all the passwords currently stored in AWS Secrets Manager. Scripts need to query AWS Secrets manager for the UID and PWD as appropriate. Note that the Secret azuresql-username is not to be used. Note that the Database Type is used in the name of the Database secrets in case access needs to be generalised.

MSSQLS using Trusted Connections, so there are no credentials for it.

DB2ISERIES uses the credentials of the user logging in so there are no separate database credentials.

The git repo contains the script azure-login.ps1. Use it with the params 'SP' '[password from AWSSecrets Manager]'
where SP stands for Service Principal which is what I have created to enable hands free login now that MFA has had to be enabled on the account. Use this in the VM from the pipeline before executing scripts that need to use the Azure PowerShell CLI.

![image](https://user-images.githubusercontent.com/4089160/197316981-5b5c4bf6-e67e-4308-a2e5-0918b32f5035.png)

