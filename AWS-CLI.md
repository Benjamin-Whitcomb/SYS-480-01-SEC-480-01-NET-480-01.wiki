## AWS_CLI

### authorized security group ingress

In order to authorize security group ingress for specific ports we want to use this module.

The commands I ran is:

aws ec2 authorize-security-group-ingress --group-name 480SecurityGroup --cidr 0.0.0.0/0 --port 22
aws ec2 authorize-security-group-ingress --group-name 480SecurityGroup --cidr 0.0.0.0/0 --port 443


We can get our subnet ID with aws ec2 describe-subnet
"SubnetId": "subnet-230cc212",
"VpcId": "vpc-e55a8d98",

### Launching an instance

You can browse the many OS options by click launch instance on the aws dashboard

![image](https://user-images.githubusercontent.com/47860616/99612870-81174400-29e4-11eb-90e1-281c320300b4.png)

We are going to use the Ubuntu 20.04 image.

To do this we need to grab the ami which is:

ami-0885b1f6bd170450c

We also need our security groupID which we can find in various ways, I just looked on the GUI.

sg-0245abc8a7e400d19

We need to use the aws ec2 run-instances module, the command is as such.

aws ec2 run-instances --image-id ami-0885b1f6bd170450c --instance-type t2.micro --count 1 --subnet-id subnet-230cc212 --key-name aws-480 --security-group-ids sg-0245abc8a7e400d19

Once that it up, we can use

aws ec2 describe-instances

to see our instances, we need to do this to find our public dns name. 

ec2-100-25-180-17.compute-1.amazonaws.com

Finally all we need to do is connect:

ssh -i /path/to/privatekey/ ubuntu@ec2-100-25-180-17.compute-1.amazonaws.com

Make sure you set a passphrase for you keys, aws wont let you use unsecured keys.



