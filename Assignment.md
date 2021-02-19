For the PG DO - CI/CD Pipeline with Jenkins class project I chose to do project 2: Architecting Jenkins Pipeline for Scale.

# Requirements
The specific requirements as laid out in the assignment were tracked as issues.
For a quick overview of the erquirements and how they were each addressed see the
[issues with requirements label](https://github.com/solter/jenkinsCICD/issues?q=label%3Arequirement+) 
(each requirement was opened with the line from the assignment, and a comment has been added that states where to find the demo material proving it was met).

# Approach
* Create a simple webapp using the [Spring Initializer web tool](https://start.spring.io) in the project's [application](../tree/main/application) folder
* Set up the Jenkins manager and two Jenkins worker nodes on AWS EC2 instances
  * Note: I set up the AWS EC2 instances on my personal AWS account
* Set up a pipeline job defining a Jenkinsfile
* Update the pipeline job to execute the build and test on the worker nodes