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


