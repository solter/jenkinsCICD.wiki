* [AWS EC2 Setup](#aws-ec2-setup)
  * [EC2 Creation](#ec2-creation)
  * [EC2 Instance Setup](#ec2-instance-setup)
* [Jenkins Setup](#jenkins-setup)  
  * [Initial System Setup](#initial-system-setup)
  * [Set Up The Credentials](#set-up-the-credentials)
  * [Add The Nodes](#add-the-nodes)
  * [Setting Up The Build Pipeline](#setting-up-the-build-pipeline)

# AWS EC2 Setup
## EC2 Creation
1. Log into AWS and navigate to the EC2 services page
2. Create 3 Ubuntu Server 20.04 LTS instances
   1. Created using t2.micro instance type
   2. Set up security group allowing 
      * all traffic from "My IP" (enabling access from local machine)
      * all traffic from the security group (enabling access accross servers)

After the creation, the security group should have a ruleset that looks like the following:

![Inbound Rules](./img/ec2_security_group_rules.png)

And there should be three instances that are running, showing up as follows:

![EC2 Instances](./img/ec2Instances.png)

## EC2 Instance Setup
### Prerequisites
1. Ensure Ansible is installed locally (not on the controller/agent vms)
   * I installed ansible into a virtual environment 
     (see the [official docs](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#virtual-environments)) 
     on a WSL version of Ubuntu).
2. Make sure you have the ssh key to access the EC2 instances

### Steps
1. Use the ansible scripts to set up the systems
   1. Navigate to the [infrastructure/ansible](../tree/main/infrastructure/ansible) directory
   2. Update the [inventory/aws.yml](../blob/main/infrastructure/ansible/inventory/aws.yml) file with your EC2 instances
      * The version that is in this repo has the inventory for Peter Solfest's instances
      * Note that Peter Solfest's instances cannot be accessed remotely anywhere but from Peter's personal PC
   3. Set up the controller server `ansible-playbook -i inventory playbooks/controller.yml`
   4. Set up the agent servers `ansible-playbook -i inventory playbooks/agent.yml`
2. Add the controller's public key to the agents
   1. ssh into the controller node
   2. Dump the public key to the screen and copy it to the clipboard (via `sudo cat /var/lib/jenkins/.ssh/id_rsa.pub`)
   3. ssh into each agent
   4. switch to the jenkins user (via `sudo -iu jenkins`)
   5. create the ssh directory (via `mkdir -p .ssh`)
   6. add the public key to the authorized keys (via `echo "KEY" >> ~/.ssh/authorized_keys`)
   7. Verify the Jenkins user on the controller can ssh into both agent machines

### Future improvements
Would be a good idea to figure out
* How to automate the process of pushing controller's public key to the agents
  * looks like this should be possible using the [ansible.posix.authorized_key plugin](https://docs.ansible.com/ansible/latest/collections/ansible/posix/authorized_key_module.html)
  * would require figuring out how to host the public key at a URL
* Setting up encrypted passwords for the ssh key and user accounts

# Jenkins Setup
Note that this must be performed _after_ the EC2 instances are set up.

## Initial system setup
1. Log into the controller EC2 instance
2. Grab the Jenkins private key reported in the /var/log/jenkins/jenkins.log file
3. Point your browser at http://EC2_CONTROLLER_HOST:8080
4. Enter the private key
5. Install the suggested plugins
6. Set up a user account
7. Navigate to Jenkins -> Manage Plugins 
8. Install the "Blue Ocean" plugin
9. Install the Ansible plugin (note that Ansible was installed via apt in the controller.yml file)

## Set Up The Credentials
### SSH For Agent Access
1. Navigate to Manage Jenkins -> Manage Credentials
2. In the Jenkins store, add a new credential to the global domain
3. Fill in the form with
   * Kind: SSH Username with private key
   * Scope: Global
   * ID: jenkins_ssh
   * Username: jenkins
   * In the "Private Key" field add the contents of the /var/lib/jenkins/.ssh/id_rsa private key file
   * Leave the passphrase empty (due to how the ssh key was generated in the previous section)

## Add The Nodes
1. Navigate to Manage Jenkins -> Manage Nodes and Clouds
2. Add a New Node named "build_agent" and check the Permanent Agent
3. Use the following settings for the agent (use defaults for non-specified fields)
   * Remote root directory: /home/jenkins/workspace
   * Labels: build
   * Launch method: Launch agents via SSH
      * Host: select one of the agent's in the inventory file (doesn't matter which one)
      * Credentials: Select the jenkins ssh credentials
      * Host Key Verification Strategy: Non verifying Verification Strategy
4. Set up a second node named "test_agent"
5. Use the same settings, except replace the "build" label with "test", and use the other EC2 instance
6. Open the master node configuration
7. Update the "Usage" to "Only build jobs with label expressions matching this node"
8. Wait a few seconds and refresh the status of the nodes
   * At this point, you should see three different nodes as shown in the following screenshot

![Running Nodes](./img/running_jenkins_nodes.png)

## Setting Up The Build Pipeline
1. Open the Blue Ocean interface in Jenkins
2. Create a "New Pipeline"
3. Create a personal access token and authenticate against GitHub
4. Select the organization
5. Select the repository
6. After it has run once, open up the configuration
7. Navigate to the "Scan Repository Triggers"
8. Check "Periodically if not otherwise run" and set the interval
   * This is necessary since the recommended EC2 setup does _not_ allow GitHub hooks to access Jenkins
