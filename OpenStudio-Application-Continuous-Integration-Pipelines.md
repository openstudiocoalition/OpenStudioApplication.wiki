This doc describes all CI processes and workflow related to Openstudio.  


1 ) [Pipelines](#Jenkins)

2 ) [Jobs](#Jobs)

3 ) [Workflow](#Workflow)



## Pipelines

[Openstudio](https://github.com/NREL/OpenStudio) is using declarative style pipelines which is just groovy code.  You can write any groovy style function, classes etc., to be used within Pipelines, however, it gets somewhat confusing as Jenkins can also reference objects/functions which are part of Jenkins plugins. These function/objects are not explicitly defined in the pipeline. 

For example, this snippet of code in a pipelines references a Jenkins plugin. 

     zip zipFile: 'build.zip', dir:'build', archive: false, glob: '**/*.dll, **/*.exe' 

This is a function that references a plugin called [Pipeline Utility Steps](https://jenkins.io/doc/pipeline/steps/pipeline-utility-steps/)


So if you see references to specific functions like the one above, it must likely references a plugin functionality. For a list of plugins that are Jenkins instance uses, please see the plugin doc in this repo.  


Normally, you would write a Jenkins file and include it within the git repo. 

Example:

    agent { docker { image 'nrel/openstudio:2.8.0' } }
       stages {
        stage('check version') {
            steps {
                sh 'openstudio openstudio_version'
            }
        }
     }


This works fine until you have lengthy Pipelines or you use the same Pipeline in other repos.  It can also get difficult when a repo has multiple active branches and uses different Jenkinsfile in a particular branch. Using Jenkins shared libraries solve this problem by creating a separate git repo to contain the Jenkins pipeline scripts.  So rather than including the entire pipeline script in your Jenkins file, you would first create a new .groovy pipeline and commit to this repo and then refer to it in your Jenkins file as follows. 


    @Library('cbci_shared_libs')_
    
    openstudio_incremental_develop()


The above Jenkins file now runs `openstudio_incremental_develop.groovy` which is stored in this repository. 


You can new shared pipeline libs first create a new branch (e.g. develop) and push to remote and open a PR to master. Then you can reference it in jenkins like this (see below) to verify the pipeline works as expected. 


    @Library('cbci_shared_libs@develop')_
    
    openstudio_incremental_develop()
   
After testing, merge PR to master and reference the groovy call normally without the '@' symbol. 


As for OpenStudio, it has two active branches - [develop](https://github.com/NREL/OpenStudio/tree/develop) and [develop3](https://github.com/NREL/OpenStudio/tree/develop3), and since each require specialized configuration options, they each have there own groovy pipeline. They could be combined together and use groovy style condition statements, but it makes it harder to work with.

Openstudio also have a different workflow for full OpenStudio full builds vs incremental builds. Full builds run the entire OpenStudio process from cloning  the repo, building, tests and uploading to Amazon S3. The incremental builds are designed so that only detected changes to source file get compiled and built. OpenStudio has very long compile/build times due to the amount of code (~1M lines), so to try and improve a faster CI response, we use incremental builds to build and test. This concept works to some degree but has a flaw when a certain source files high in the dependency chain get changed, it has the effect of causing a full rebuild. 

Pipelines for __develop__ branch 

[/vars/openstudio_full_build_develop](https://github.com/NREL/cbci_jenkins_libs/blob/master/vars/openstudio_full_build_develop.groovy)

[/vars/openstudio_incremental_develop](https://github.com/NREL/cbci_jenkins_libs/blob/master/vars/openstudio_incremental_develop.groovy)

Pipelines for __develop3__ branch 

[/vars/openstudio_full_build_develop3](https://github.com/NREL/cbci_jenkins_libs/blob/master/vars/openstudio_full_build_develop3.groovy)

[/vars/openstudio_incremental_develop3](https://github.com/NREL/cbci_jenkins_libs/blob/master/vars/openstudio_incremental_develop3.groovy)


## Jobs

Jobs are the executed pipelines. They are configured in  Jenkins and can run on different types of events that get triggered. For Openstudio we define two types of jobs - 1 ) Pull Request and 2) nightly builds

__Pull Request__

Any Pull Request to either develop or develop3 branch combined with adding the GitHub label "Pull Request - Ready for CI" will trigger Jenkins to launch an incremental build job for that PR. 

For instance, if you created a new PR called "BugFix-201" and the target is to develop, this will trigger Jenkins to launch the pipeline. [vars/openstudio_incremental_develop](vars/openstudio_incremental_develop)


__Nightly Full Builds Request__ 

Jenkins is configured to run a scheduled full build job nightly for develop and develop3 branches. This will cover the entire process of cloning the repo at the head of the respective branch and build, test and upload artifacts to S3. 

In addition to that, each nightly job on completion will trigger another job to launch regression tests. 

## Workflow

The general OpenStudio CI workflow is to 

1)  clone the repo 
2)  create a new branch
3)  create a pull request 
4)  review pull request
5)  add pr label 'Pull Request - Ready for CI'
6)  test and repeat 4-6 as needed via incremental pipeline job
7)  merge to develop, develop3
8)  nightly builds 
9)  published artifacts
