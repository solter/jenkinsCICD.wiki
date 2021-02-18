* [AWS EC2 Setup](#aws-ec2-setup)

# AWS EC2 Setup
## EC2 creation
1. Log into AWS and navigate to the EC2 services page
2. Create 3 Ubuntu Server 20.04 LTS instances
  * Created using t2.micro instance type
  * Set up security group allowing all traffic from "My IP"
![Running instances](https://github.com/solter/jenkinsCICD/wiki/img/ec2Instances.png)

## EC2 Instance Setup
### Prerequisites
* Ensure Ansible is installed
  * I installed ansible into a virtual environment 
    (see the [official docs](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#virtual-environments)) 
    on a WSL version of Ubuntu).
* Make sure you have the ssh key to access the EC2 instances