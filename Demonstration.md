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
![Build Screenshot](./img/req1Evidence.png)

showing a successful maven build (executed in the [application](../../application) directory)
with 1 passing unit test and finishing with the spring-boot package step.

# Create Jenkins Architecture across AWS EC2 instances 
[Requirement #2](../../issues/2)

## Create an AWS EC2 server instance with Jenkins install to act as the controller
Here is the screenshot of the Jenkins agent running on the `ec2-18-191-49-118.us-east-2.compute.amazonaws.com` instance:
![Jenkins running on Controller](./img/jenkins_exists_on_controller.png)

Note that the EC2 instance name is only apparent in the URL.

## Create two other AWS EC2 instances
Here is a screenshot of the EC2 dashboard showing three EC2 instances running:
![Three EC2 Instances](./img/ec2Instances.png)

## Configure two non-controller instances as distinct Jenkins agents
Here are the three Jenkins nodes reported as running:
![Jenkins Nodes](./img/running_jenkins_nodes.png)

And here is the configuration for each node:

**Build Node**

![Build Node Config](./img/build_agent_node_cfg.png)

**Test Node**

![Test Node Config](./img/test_agent_node_cfg.png)

**Controller (master) Node**

![Controller Node Config](./img/controller_node_cfg.png)

showing that the build and test nodes are running on the EC2 instances which are _not_ running the controller.

# Create Jenkins build pipeline
[Requirement #3](../../issues/3)
## Create pipeline job with a JenkinsFile
The pipeline is defined in the [JenkinsFile](../../JenkinsFile) at the root of the repo.
Here is a screenshot of Jenkins using the pipeline file to perform builds:

![Job History](./img/job_history.png)

## Configure pipeline to have a build and a test stage
The screenshot below shows that the job is configured as two distinct build and test stages

![Build and Test stages](./img/multistage_job.png)

## Configure pipeline build triggers on the controller instance
The screenshot from the job configuration below shows that the job is configured to poll GitHub for any updates
every two minutes

![Job Triggers](./img/job_trigger.png)

# Distribute pipeline tasks across agents
[Requirement #4](../../issues/4)

## Build (compile) stage will be performed exclusively on one agent
On [line 6 of the JenkinsFile](../../blob/main/JenkinsFile#L6), the build stage is configured to only run on
the node with the "build" label (which will be the ec2-3-133-147-115 EC2 server as shown above).

The log for the build stage shows that this is indeed the case, where the controller is the ec2-18-191-49-118 server
but the hostname on which the stage executes is the ip-172-31-4-122 (which corresponds with the ec2-3-133-147-115 server
as shown in the EC2 instances configuration above)

![Selected logs from the Build stage](./img/build_stage_logs.png)

## Testing will be performed exclusively on the other agent
On [line 17 of the JenkinsFile](../../blob/main/JenkinsFile#L17), the test stage is configured to only run on
the node with the "test" label (which will be the ec2-18-217-113-54 EC2 server as shown above).

The log for the build stage shows that this is indeed the case, where the controller is the ec2-18-191-49-118 server
but the hostname on which the stage executes is the ip-172-31-15-44 (which corresponds with the ec2-18-217-113-54 server
as shown in the EC2 instances configuration above)

![Selected logs from the Build stage](./img/test_stage_logs.png)

## Agent selection will be specified in the JenkinsFile
As mentioned above, the allocation of stage execution is done in the [JenkinsFile](../../blob/main/JenkinsFile).

## Controller must monitor status of stages on agents
As shown in the images above, the Jenkins instance running on the controller server has complete
visibility into the job process in the stages running on the different agent servers.
