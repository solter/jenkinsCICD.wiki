# Requirements
The specific requirements as laid out in the assignment were tracked as issues.
For a quick overview of the erquirements and how they were each addressed see the
[issues with requirements label](https://github.com/solter/jenkinsCICD/issues?q=label%3Arequirement+) 
(each requirement was opened with the line from the assignment, and a comment has been added that states where to find the demo material proving it was met).

# Approach
* Create a simple webapp using the [Spring Initializer web tool](https://start.spring.io) in the project's [application](../../application) folder
* Set up Jenkins on the server
* Set up an AWS EC2 instance to run tomcat
* Generate build job, test and deploy jobs within Jenkins (triggering each other in a poor-man's pipeline)