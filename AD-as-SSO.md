Just a quick little note on how to login to our vcenter through our domain.

go to menu --> administration --> single sign on --> configuration

Change the lifetime to 0 so AD can handle password lifetime, not vcenter.

Go to active directory Domain and join the domain.

to reboot we need to connect on the management port so

https://vcenter.ben.local:5480

then do actions --> reboot

this will take some time.

Then go to identity sources.

add identity source and keep defaults

make the new source default and move to users and groups --> groups --> administrators

add users and search for domain admins in your domain

once added we can log out of the local admin and use our domain admin accounts.


