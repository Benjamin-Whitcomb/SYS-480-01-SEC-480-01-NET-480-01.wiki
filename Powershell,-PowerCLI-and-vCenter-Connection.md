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

Now we can connect to our server 

**Connect-VIServer -server vcenter.ben.local**

Login in as your administrator user and youre in!

**Get-VM** will list al machines on the server.

### Cloning

First, in vsphere, we need to make a new folder

![image](https://user-images.githubusercontent.com/47860616/95374697-aa549880-08ac-11eb-85fe-da3ba16a629c.png)

Once this is made we need to store one of our VMs as a variable 

**$basevm = get-vm -name "centos7"** (or the name of your vm as shown in get-vm.

![image](https://user-images.githubusercontent.com/47860616/95375728-07048300-08ae-11eb-8919-992cba637e22.png)

We now will use that variable to find the snapshot and store it as a variable

**$snapshot = get-snapshot -VM $basevm -name "Base"**

Now we can set our host as a variable as well

![image](https://user-images.githubusercontent.com/47860616/95376868-bbeb6f80-08af-11eb-9eee-8126945db395.png)

Datastore as well

![image](https://user-images.githubusercontent.com/47860616/95377215-4207b600-08b0-11eb-873d-1051672c9a3f.png)

and finally that new folder

![image](https://user-images.githubusercontent.com/47860616/95377368-767b7200-08b0-11eb-9fe5-aa4af148448e.png)

### Actually making the clone.

Bring all the variables together and we have a command that makes a new linked vm

![image](https://user-images.githubusercontent.com/47860616/95377785-09b4a780-08b1-11eb-92c0-739768eeb2bb.png)

it should appear in that new folder

![image](https://user-images.githubusercontent.com/47860616/95377941-38328280-08b1-11eb-9428-18d80e81736b.png)

now that we have made that new linked clone. We can make an unlinked clone.

Right click on the new clone, and chose clone.

Give it a name that distinguishes it from the other and create it like you would any other VM.

Take a snapshot and name it base.

we can now delete the linked clone.

**Repeat for all other VMs that we made a snapshot for**

![image](https://user-images.githubusercontent.com/47860616/95381371-0ec82580-08b6-11eb-95b7-7e44fb4cc095.png)




