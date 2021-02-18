This page demonstrates that all the requirements for the assginment were met.

# Table of Contents
* [Create Spring Boot App](#create-spring-boot-app)
* [Create Jenkins Architecture across AWS EC2 instances](#create-jenkins-architecture-across-aws-ec2-instances)
* [Create Jenkins build pipeline](#create-jenkins-build-pipeline)
* [Distribute pipeline tasks across agents](#distribute-pipeline-tasks-across-agents)

# Create Spring boot app
[Requirement #1](../../issues/1)

This was further decomposed into the following sub-requirements:
1. Use Maven for the build tool
2. Use spring boot to create a simple application
3. Create at least one JUnit test
4. Use Git to track the history of the application

Sub-requirement (4) can be verified since this is a GitHub repository.
The history of the work done on this repository can be found on the 
[Insights: Network](https://github.com/solter/jenkinsCICD/network) page.

The first 3 sub-requirements can be seen to be met by the from the following screenshot:
![Build Screenshot](https://github.com/solter/jenkinsCICD/wiki/img/req1Evidence.png)
showing a successful maven build (executed in the [application](../../application) directory)
with 1 passing unit test and finishing with the spring-boot package step.

# Create Jenkins Architecture across AWS EC2 instances 
[Requirement #2](../../issues/2)
## Create an AWS EC2 server instance with Jenkins install to act as the controller

## Create two other AWS EC2 instances

## Configure two non-controller instances as distinct Jenkins agents

# Create Jenkins build pipeline
[Requirement #3](../../issues/3)
## Create pipeline job with a JenkinsFile

## Configure pipeline to have a build and a test stage

## Configure pipeline build triggers on the controller instance (do a scheduled and on-push trigger)

# Distribute pipeline tasks across agents
[Requirement #4](../../issues/4)
## Build (compile) stage will be performed exclusively on one agent

## Testing will be performed exclusively on the other agent

## Agent selection will be specified in the JenkinsFile

## Controller must monitor status of stages on agents
