# Powershell, PowerCLI and vCenter Connection

### installing PowerShell

We are gping to install powershell on our ubuntu vm.

**sudo snap install powershell --classic**

![image](https://user-images.githubusercontent.com/47860616/95358816-7753da00-0897-11eb-84d4-e790ba112b49.png)

We also need to install visual studio using snap

**sudo snap install code --classic**

and now the powershell extension

**code ---install-extension ms-vscode.Powershell**

### Using powershell

now you can enter powershell with the **pwsh** command

![image](https://user-images.githubusercontent.com/47860616/95360357-42488700-0899-11eb-9079-ccf4aff8ef53.png)

Now that everything is installed and working we are going to use powershell to install MORE things.

![image](https://user-images.githubusercontent.com/47860616/95360777-e0d4e800-0899-11eb-96ea-c42fbfff3f16.png)

say yes to all and let it go, this may take some time.

Once installed, you can double check the installation with

**Get-Module VMWare.PowerCI -ListAvailable**

Now we need to do a few housekeeping things.

First, we need to ignore bad certs

**Set-PowerCLIConfiguration -InvalidCertificateAction Ignore**

and then we need to stop participating in the vmware ceip

**Set-PowerCLIConfiguration -ParticipateInCeip $false -Scope User**