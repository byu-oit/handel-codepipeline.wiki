# Introduction
*Stage Deployers* are the part of Handel-CodePipeline that do the actual work of creating CodePipeline stages. To implement a Stage Deployer, you implement a JavaScript module that adheres to a certain contract. Those methods are then invoked by the Handel-CodePipeline framework at the proper time to deploy stages defined in the Handel-CodePipeline file.

# Process
To implement a new stage deployer, do the following:

1. Create a new directory at ```src/stages/<service_type>```, where <service_type> is the 'type' element that will be used for the service in the Handel-CodePipeline file. For example, if you're creating a stage where the user will specify ```type: mystage``` in their pipeline definition, you would create a directory named ```src/stages/myservice```.
2. In that directory, create a file named ```index.js```. That file will be the entry point to your Stage Deployer.
3. In ```index.js```, implement the contract methods in the way that makes sense for the stage you're implementing.
4. Write tests for the Stage Deployer in ```test/stages/<service_type>/<service_type>-test.js```.

# Stage Deployer Contract
In order to implement a Stage Deployer, you must export methods in the deployer module that conform to the following contract:

```
/**
 * Checks the given stage for required parameters and correctness. This provides
 * a fail-fast mechanism for configuration errors before pipeline deploy is attempted.
 *
 * @param {StageConfig} stageConfig - The configuration from the Handel-CodePipeline file for the stage
 * @returns {Array} - 0 or more String error messages
 */
exports.check = function (stageConfig) { }

/**
 * Ask for any required secrets for the stage type from the user.
 *
 * @param {StageConfig} stageConfig - The configuration from the Handel-CodePipeline file for the stage
 * @returns {Promise.<StageSecrets>} - A Promise of StageSecrets results from the user.
 */
exports.getSecretsForStage = function (stageConfig) { }

/**
 * Deploy any resources required for the stage (CodeBuild projects, Lambdas, etc.) and return the AWS
 * CodePipeline Stage Definition to use when creating the stage in the pipeline
 *
 * @param {StageContext} stageContext - The StageContext object defining the stage to be deployed
 * @param {AccountConfig} accountConfig - The AccountConfig object defining the network setup for the pipeline
 * @returns {Promise.<AWS.CodePipeline.StageDefinition>} - A Promise of the CodePipeline Stage Definition for the pipeline to use when creating the stage
 */
exports.deployStage = function (stageContext, accountConfig) { }

/**
 * Delete any resources used by the stage (CodeBuild projects, Lambdas, etc.)
 * This stage does not need to worry about deleting the pipeline; it will be deleted at a later point,
 *
 * @param {StageContext} stageContext - The StageContext object defining the stage to be deployed
 * @param {AccountConfig} accountConfig - The AccountConfig object defining the network setup for the pipeline
 * @returns {Promise.<AWS.CodePipeline.StageDefinition>} - A Promise of the CodePipeline Stage Definition for the pipeline to use when creating the stage
 */
exports.deleteStage = function (stageContext, accountConfig) { }
```
