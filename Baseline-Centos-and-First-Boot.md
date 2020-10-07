# Baseline Centos and First Boot

### Install and prep

As per usual. We need to upload our iso from wherever it may be.

Once this is done we need to make a new VM with a few tweaks to the default settings.

Add a hard drive and give it 30GB of space, make sure both HDDs are thin provisioned and continue.

Install the OS on the smaller disk and select infrastructure server under software selection.

Create your user and root password.

Once you are able to login, do so and update your machine with

**sudo yum update -y**

Once updated, clean the yum cache with

**sudo yum clean all**

and finally unconfig the system with

**sys-unconfig**

At this point your system will shutdown and you need to disonnect the iso in vcenter.

Make a snapshot named base and youre done.

