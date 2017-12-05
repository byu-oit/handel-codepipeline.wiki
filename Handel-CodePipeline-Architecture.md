# Introduction
This document contains information on the architecture of the Handel-CodePipeline library.

# Handel Architecture
The following simple layer diagram describes the architecture of Handel:

[[/images/handel-codepipeline-architecture.jpg]]

## Actions
The Handel-CodePipeline CLI supports multiple *actions*. There are currently three actions:

* Deploy - Deploys a pipeline from a Handel-CodePipeline file.
* Delete - Deletes an pipeline in a Handel-CodePipeline file.
* Check - Checks the Handel-CodePipeline file for errors

### Deploy Action
The Deploy action creates any resources needed for each *stage* in the pipeline, then creates the overall pipeline from the Stage Definitions returned by the Stage Deployers.

### Delete Lifecycle
The Delete action deletes the pipeline, then calls each Stage Deployer to delete all resources (if any) created for use by that pipeline stage.

### Check Action
The Check action looks at each stage definition in the HandelCodePipeline file and returns a combined list of errors, if any, for the Handel-CodePipeline file.

## Stage Deployers
Each stage in a pipeline must have a corresponding *Stage Deployer*. Each stage deployer implements a contract that is called by the Handel-CodePipeline framework. See [[Creating a New Stage Deployer]] for information on the Stage Deployer contract.

For example, when the *handel* stage is being deployed by the Handel-CodePipeline library, the library calls the *deployStage* method in the Handel Stage Deployer.

## Deployer Common Modules
Stage deployers share a lot of common functionality, such as creating and updating CloudFormation templates, uploading files to S3, etc. Handel-CodePipeline has a few modules used by multiple stage deployers to support these shared activities.