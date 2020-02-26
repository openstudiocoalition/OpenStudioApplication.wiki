OpenStudio Application uses [Jenkins](https://jenkins.io/) as it's Continuous Integration (CI) engine. The CI is responsible for building, testing and deploying packages while integrating with GitHub. This document describes the general workflow for how Jenkins is setup. Separate wiki pages discuss the Jenkins [Pipelines](https://github.com/NREL/OpenStudioApplication/wiki/OpenStudio-Application-Continuous-Integration-Pipelines) and [Infrastructure](https://github.com/NREL/OpenStudioApplication/wiki/OpenStudio-Application-Continuous-Integration-Infrastructure) in more detail.  


## Contents

- [Pull Requests](#pull-requests)
- [Nightly Builds](#nightly-builds)
- [Uploaded CI Packages](#uploaded-ci-packages)
- [CI Package Naming Convention](#ci-package-naming-convention)
- [CI Jobs](#ci-jobs)

## Pull Requests

OpenStudio CI automatically builds and tests OpenStudio pull requests [OpenStudio pull requests](https://github.com/NREL/OpenStudioApplication/wiki/OpenStudio-Application-Pull-Requests). These are configured to use a persistent volume to store the Git repo so the CI only needs to build the incremental change (diff) versus rebuilding the entire project. 

## Nightly Builds

In addition to building Pull Requests, the CI is configured to build nightly runs. These runs are configured to build from scratch (minus the dependencies).  

## Uploaded CI Packages

CI uses AWS S3 (https://aws.amazon.com/s3/) to upload and store build artifacts. 

## CI Package Naming Convention

Package naming convention is as follows:
* OpenStudioApplication: NAME-MAJOR.MINOR.PATCH.SHA-OPERATING_SYSTEM.FILE_TYPE

Package naming examples are as follows:
* OpenStudiApplication-1.0.0.b5c323884e-Darwin.dmg

## CI Jobs

The CI Jobs are configured using [Jenkins Scripted Pipelines](https://jenkins.io/doc/book/pipeline/syntax/#scripted-pipeline), which uses [Groovy](https://groovy-lang.org/) that is a general-purpose language and is very flexible on how to can script a CI job.  

The Jenkins CI runs jobs on PRs to target branch and nightly builds only. It can also be configured to run in a different manner (e.g. all commits to all branches) if desired. 
