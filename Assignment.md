For the PG DO - Configuration Management with Chef, Puppet and Ansible class project I chose to do project 1: CI/CD Deployment using Ansible CM Tool.

# Requirements
* Set up a Jenkins Server which supports Ansible provisioning (via the Ansible plugin)
* Use Jenkins to build, test and deploy a Spring Boot WebApp
* Have Jenkins invoke ansible to deploy (copy and start) the webapp to the target web server

# Approach
* Create a simple webapp using the [Spring Initializer web tool](https://start.spring.io) in the project's [application](../tree/main/application) folder
* Set up the Jenkins manager and two Jenkins worker nodes on AWS EC2 instances
  * Note: I set up the AWS EC2 instances on my personal AWS account
* Set up a pipeline job defining a Jenkinsfile
* Update the pipeline job to execute the build and test on the worker nodes
* Update the pipeline job to deploy the webapp using the Ansible plugin (see the [JenkinsFile](../tree/main/JenkinsFile))
* Create the deploy playbook to copy over the Spring Boot jar, then start it as a webserver (see [deploy.yml](../tree/main/infrastructure/ansible/playbooks/deploy.yml))