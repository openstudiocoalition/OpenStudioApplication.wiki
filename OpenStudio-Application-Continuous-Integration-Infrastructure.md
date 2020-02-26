This doc describes the infrastructure necessary to support the OpenStudio CI processes as well as infrastructure you can use for own building and testing purposes. 


1 ) [Jenkins](#Jenkins)

2 ) [Plugins](#Plugins)

3 ) [AWS](#AWS) 

4 ) [Agents](#Agents)

5 ) [Access](#Access)

7 ) [Launching_VMs](#Launching_VMs)

8 ) [Secrets](#Secrets)

9 ) [Instance_Types](#Instance_Types)

10 ) [AMI](#AMI)

11 ) [Mac](#Mac)


## Jenkins

[Openstudio](https://github.com/NREL/OpenStudio) CI using Jenkins to manage the CI process. The Jenkins instance is using an official [Jenkins docker](https://hub.docker.com/r/jenkins/jenkins/) container release , however, we are extending the image to support a few other tools so we create new images.  Although most of the docs here are geared towards the OpenStudio CI process, the Jenkins instance is a general-purpose CI/CD system.  

The Jenkins docker image runs in http insecure mode so it is being served by nginx over https. Nginx runs behind a firewall and only allows IP ranges. Your client machine must belong to these IP ranges to connect to the Jenkins.


## Plugins

Jenkins is highly customizable via plugins which is both good and bad. Good because many 3rd party type plugins offer features that are outside the core Jenkins library, and many of them are very useful. The bad is each Jenkins instance has different sets of plugins so it's not easily portable. Below is a list of customized Jenkins plugins in the event the instance needs to be to re-created from scratch.  Note that this NREL instance is backed up using AWS snapshots so this would be more for another setup outside of AWS that would like to replicate our setup. 


Please refer to xml output that will get routinely updated with Jenkins plugins. 


## AWS 

Nginx, Jenkins instance, and build agents for Windows and Linux all run within AWS.


## Agents

The core of CI are the build agents which actually do the building, testing and deploying. Since this is a cross-platform app, we have build agents for Linux, Mac, and Windows. Linux and Windows VMs are created within AWS and are configured in Jenkins using the [EC2 Plugin](https://wiki.jenkins.io/display/JENKINS/Amazon+EC2+Plugin). The EC2 plugin allows Jenkins to provision new VMs bases on AMI IDs, and it also allows you to start and stop existing VMs.  The main benfit to use this plugin is conserving costs as building OpenStudio (especially on large core VMs) can get expensive. Using EC2 allows us to dynamically provision instance only when executing jobs vs running the VMs constantly. 


## Access

To access [Jenkins CI](https://ci.commercialbuildings.dev/) you need to the NREL network either on-site or connected to the VPN. 

Jenkins uses Github OAuth for authentication. Users will need a GitHub account and belong to the NREL org in GitHub. Jenkins inherits the same access controls set by GitHub. Meaning if you are an admin on a repo, then you are admin for the corresponding project in GitHub.  

For your own building and testing purposes you can access the same CI Build agents images and spin up your own instances. 

To access the AWS build images. 

1 ) You can launch any of the Linux and Windows build agents to debug, build, test, configure., etc.  Once you are logged into AWS  you can follow the steps below to launch a windows or linux instance.  

## Launching_VMs

**Launching Linux AWS AMI**

1 ) Once logged into AWS console choose AMIs

2 ) Select the AMI. 

3 ) Choose instances type.

4 ) Select subnet. Leave everything else default

5 ) Choose default storage amount

6 ) Add tags if you want (not necessary)

7 ) Select pre-configured security group

8 ) Click launch

9 ) Select a preconfigured encryption key. 

10 ) Go back to EC2 Instanced page and check for newly spawned instance.


**Launching Windows AWS AMI**

Launching Windows is pretty much the same as Linux. The only differences are the security group and the method you use to connect to the instance once it's spawned. Windows uses Remote Desktop Protocol (RDP) to connect to it. Follow the same steps for Linux (1-6) and then assign the security group and launch. 


1-6 ) (see Linux steps above) 

7 ) Select the security group for Windows. 

8 ) Click Launch

9 )  Select the encryption key.  

10 ) Go back to EC2 Instanced page and check for newly spawned instance. Note the private IP address. You will use this IP to connect to it. 

Once you have 1 & 2, you will use Remote Desktop Protocol (RDP)to connect. Use the private IP and then enter the user and password when prompted.  


## Secrets

TODO

## Instance_Types

The instance type is the amount of resources to allocated to the spawned instance (e.g. cpus, memory, disk).  OpenStudio CI uses the AWS compute optimized type instances prefixed with "c5." and those are generally preferred over other choices. 

Full Builds: C5.18xlarge (72 cores)
Incremental Builds: C5.4xlarge (16 cores) 

Do NOT run a C5.18xlarge for a long period of time (more than 6 hours) as these are expensive to run. If you want to speed up the initial build of OpenStudio, you can use the C5.18xlarge and then when the build is complete, you can switch to C5.4xlarge type to do incremental builds and testing. 

Always stop your instance(s) when not using it and when you are finished terminate the instance to keep things tidy in the workspace.  

## AMI

All images in AWS are referenced by an Amazon Instance Identifier or better known as "AMIs"

You can also build your own custom AMIs that have pre-loaded software. We do this for OpenStudio since there are many software dependencies needed to build and test OpenStudio. 

## Mac

All the above works directly within Amazon Web Services. Ideally, we'd have Mac AMI that we could use just like Linux and Windows, but you cannot do that within Amazon. And while you might be able to get this to work (e.g. configuring VMware Fusion on AMI) it's not legal per the apple licensing. So we have 2 mac mini's that are racked in the NREL data center. Each mac mini has VMWare Fusion and we run OpenStudio Images to build and test. 

The setup of this nowhere near as nice as AWS but this is the best we can do with Macs. 


Running on those physical machines is VMWare Fusion which runs a VM to build and test OpenStudio. These VMs are continuously running and be accessed anywhere on the NREL network. We have a NAT configured to forward traffic based on IP and a supervisord managing the uptime for both the NAT and VMWare Fusion. 

We have the following IPs open and reserved for the NAT on each of the mac physical machines. 

ports 10221- 10225 

Right now we only have one VM Instance running, so only port 10221 is active and accepting connections. To log into these machines you can be anywhere on the NREL network and run the following: 

OpenStudio VMWare Instance 1

ssh -i jenkins-ci-slave_rsa jenkins@10.20.6.233 -p 10221

OpenStudio VMWare Instance 2

ssh -i jenkins-ci-slave_rsa jenkins@10.20.6.232 -p 10221

OpenStudio VMWare Instance 1 is dedicated to CI so do not use this one for local testing. Instance 2 is shared between CI and local debug testing. 

There already exists a direct structure on these two build and test OpenStudio. Please use these directories to build and test and then remove the contents of the directory when you are done. 

    $ cd /Users/jenkins/git/OpenStudioFull
    $ rm -rf * 
    $ git clone ...
    $ #do work#
    $ rm -rf * when finished


The VM Image being used can also be downloaded and ran locally within your VMWare Fusion setup. This image is routinely updated to build both develop and develop3 branches. 

https://s3.amazonaws.com/openstudio-dependencies/osx-vmware-fusion-images/openstudio_osx_10_14.ova






















