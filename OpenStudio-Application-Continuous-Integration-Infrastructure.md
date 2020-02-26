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

[Openstudio](https://github.com/NREL/OpenStudio) CI using Jenkins to manage the CI process. The Jenkins instance is using an official [Jenkins docker](https://hub.docker.com/r/jenkins/jenkins/) container release , however, we are extending the image to support a few other tools so we create new images.  Although most of the docs here are geared towards the OpenStudio CI process, the Jenkins instance is setup to server the entire Commercial Buildings group. 

[Commercial Buildings Jenkins](https://ci.commercialbuildings.dev/)  **Must** be on NREL network.  

 The Jenkins docker image runs in http insecure mode so it is being served by nginx over https. Nginx runs behind an NREL firewall and only allows IP source addresses within the NREL subnets. Your client machine will need to be connected to NREL either physically on-site or by VPN to access the Jenkins UI. 



## Plugins

Jenkins is highly customizable via plugins which is both good and bad. Good because many 3rd party type plugins offer features that are outside the core Jenkins library, and many of them are very useful. The bad is each Jenkins instance has different sets of plugins so it's not easily portable. Below is a list of customized Jenkins plugins in the event the instance needs to be to re-created from scratch.  Note that this NREL instance is backed up using AWS snapshots so this would be more for another setup outside of AWS that would like to replicate our setup. 


Please refer to xml output that will get routinely updated with Jenkins plugins. 

<insert xml link here when available> 


## AWS 

Everything runs within the NREL AWS. 

 Project: "nrel-combldg-osci"
 Region:  "US West (Oregon) Zone." 
 
 You will need to contact AWS NREL team to get access to this AWS project.  


## Agents

The heart of CI for openstudio are the build agents which actually do the building, testing and deploying. Since this is a cross-platform app, we have build agents for Linux, Mac, and Windows. Linux and Windows VMs are created within AWS and are configured in Jenkins using the [EC2 Plugin](https://wiki.jenkins.io/display/JENKINS/Amazon+EC2+Plugin). The EC2 plugin allows Jenkins to provision new VMs bases on AMI IDs, and it also allows you to start and stop existing VMs.  The main benfit to use this plugin is conserving costs as building OpenStudio (especially on large core VMs) can get expensive. Using EC2 allows us to dynamically provision instance only when executing jobs vs running the VMs constantly. 



## Access

To access [Jenkins CI](https://ci.commercialbuildings.dev/) you need to the NREL network either on-site or connected to the VPN. 

Jenkins uses Github OAuth for authentication. Users will need a GitHub account and belong to the NREL org in GitHub. Jenkins inherits the same access controls set by GitHub. Meaning if you are an admin on a repo, then you are admin for the corresponding project in GitHub.  

For your own building and testing purposes you can access the same CI Build agents images and spin up your own instances. 

To access the AWS build images. 

1 ) You will access to the NREL CI AWS account

  Account: nrel-combldg-osci
  AWS Link: https://console.aws.amazon.com
  Region: US West (Oregon)
  
  You will need to contact the NREL AWS cloud team if you do not have an account. christopher.webber@nrel.gov


2 ) You can launch any of the Linux and Windows build agents to debug, build, test, configure., etc.  Once you are logged into AWS and in the US West (Oregon) you can follow the steps below to launch a windows or linux instance.  

## Launching_VMs

**Launching Linux AWS AMI**

1 ) Once logged into AWS console choose AMIs
![](./img/aws_linux_step1.png)

2 ) Select the AMI you want (see Instance_Type section below for more info)
![](./img/aws_linux_step2.png)

3 ) Choose instances type (see Instance_Type section below for more info)
![](./img/aws_linux_step3.png)

4 ) Select private-2a under subnet. Leave everything else default
![](./img/aws_linux_step4.png)

5 ) Choose default storage amount
![](./img/aws_linux_step5.png)

6 ) Add tags if you want (not necessary)
![](./img/aws_linux_step6.png)

7 ) Select "linux-build-agents" for security group
![](./img/aws_linux_step7.png)

8 ) Click launch
![](./img/aws_linux_step8.png)


9 ) Either select the "jenkins-ci-slave_rsa" or you can add you own keys
(see below for how to use the jenkins-ci-slave_rsa CI keys )
![](./img/aws_linux_step9.png)

10 ) Go back to EC2 Instanced page and check for newly spawned instance.
Note the private IP address circled in red. You will use this IP to connect to it. 
![](./img/aws_linux_step10.png)


Connecting to newly linux spawned instances you need two things. 

1 ) You will need to one the NREL network to connect to this instance using the private ip

2 ) The "jenkins-ci-slave_rsa" rsa private key (See Secrets section on getting those)

Once you have 1 & 2 just run ssh as followws: 

ssh -i jenkins-ci-slave_rsa ubuntu@INTERNAL_IP




**Launching Windows AWS AMI**

Launching Windows is pretty much the same as Linux. The only differences are the security group and the method you use to connect to the instance once it's spawned. Windows uses Remote Desktop Protocol (RDP) to connect to it. Follow the same steps for Linux (1-6) and then assign the security group and launch. 


1-6 ) (see Linux steps above) 

7 )   Select "windows-build-agents" for security group
![](./img/aws_windows_step7.png)

8 ) Click Launch

9 )  Select the "jenkins-ci-slave_rsa" 
![](./img/aws_linux_step9.png)

10 ) Go back to EC2 Instanced page and check for newly spawned instance.Note the private IP address. You will use this IP to connect to it. 
![](./img/aws_windows_step10.png)

Connecting to newly linux spawned instances you need two things. 

1 ) You will need to one the NREL network to connect to this instance using the private ip

2 ) You will need to get the user name and password (see Secrets section in this doc) 

Once you have 1 & 2, you will use Remote Desktop Protocol (RDP)to connect. Use the private IP and then enter the user and password when prompted.  


## Secrets

Rather than storing the secrets in this repo, all the secrets used to connect to the AMI are stored in a shared secured folder. Please email tim.coleman@nrel.gov to request access for this shared folder. 

## Instance_Types

The instance type is the amount of resources to allocated to the spawned instance (e.g. cpus, memory, disk).  OpenStudio CI uses the AWS compute optimized type instances prefixed with "c5." and those are generally preferred over other choices. 

Full Builds: C5.18xlarge (72 cores)
Incremental Builds: C5.4xlarge (16 cores) 

Do NOT run a C5.18xlarge for a long period of time (more than 6 hours) as these are expensive to run. If you want to speed up the initial build of OpenStudio, you can use the C5.18xlarge and then when the build is complete, you can switch to C5.4xlarge type to do incremental builds and testing. 

Always stop your instance(s) when not using it and when you are finished terminate the instance to keep things tidy in the workspace.  

## AMI

All images in AWS are referenced by a Amazon Instance Identifier or better known as "AMIs"

You can also build your own custom AMIs that have pre-loaded software. We do this for OpenStudio since there are many software dependencies needed to build and test OpenStudio. 

As of writing this, OpenStudio has two active branches - develop and develop3 - and each have a different dependency needs so we have different AMI to support each branch. 

**develop** 

Linux: openstudio-ubuntu-1604-agent-100gb-disk-1558477829

Windows:   openstudio-win-server-2019-vs-2013-build-agent-100gb-disk-1557850615

**develop3** 

Linux: openstudio-ubuntu-1604-agent-100gb-disk-1558477829

Windows: openstudio-win-server-2019-vs-2017-build-agent-100gb-disk-155785061


Note that these AMIs do change. We generally try to keep only two of AMI listed but if there are two, always choose the latest time stamped epoch version. 

## Mac

All the above works directly within Amazon Web Services. Ideally, we'd have Mac AMI that we could use just like Linux and Windows, but you cannot do that within Amazon. And while you might be able to get this to work (e.g. configuring VMware Fusion on AMI) it's not legal per the apple licensing. So we have 2 mac mini's that are racked in the NREL data center. Each mac mini has VMWare Fusion and we run OpenStudio Images to build and test. 

The setup of this nowhere near as nice as AWS but this is the best we can do with Macs. 

The physical machines are configured with static IPs: 

COMMBLDG-34099s (10.20.6.233)

COMMBLDG-34098s (10.20.6.232)

These can be accessed by either using the vnc screen share or ssh. (See secrets for access). Again, you need to be on the NREL network. You probably do not need to access these unless your are doing VMWare maintenance. Read below to access the VM instances. 

Running on those physical machines is VMWare Fusion which runs a VM to build and test OpenStudio. These VMs are continuously running and be accessed anywhere on the NREL network. We have a NAT configured to forward traffic based on IP and a supervisord managing the uptime for both the NAT and VMWare Fusion. 

NREL Cyber team has opened up a range of high level ports to route traffic to the VM. We have the following IPs open and reserved for the NAT on each of the mac physical machines. 

ports 10221- 10225 

Right now we only have one VM Instance running, so only port 10221 is active and accepting connections. To log into these machines you can be anywhere on the NREL network and run the following: 

OpenStudio VMWare Instance 1

ssh -i jenkins-ci-slave_rsa jenkins@10.20.6.233 -p 10221

OpenStudio VMWare Instance 2

ssh -i jenkins-ci-slave_rsa jenkins@10.20.6.232 -p 10221


OpenStudio VMWare Instance 1 is dedicate to CI so do not use this one for local testing. Instance 2 is a shared between CI and local debug testing. 

There already exists a directly structure on these two build and test OpenStudio. Please use these  directories to build and test and then remove the contents of the directory when you are done. 

    $ cd /Users/jenkins/git/OpenStudioFull
    $ rm -rf * 
    $ git clone ...
    $ #do work#
    $ rm -rf * when finished


The VM Image being used can also be downloaded and ran locally within your VMWare Fusion setup. This image be routinely updated to build both develop and develop3 branches. 

https://s3.amazonaws.com/openstudio-dependencies/osx-vmware-fusion-images/openstudio_osx_10_14.ova






















