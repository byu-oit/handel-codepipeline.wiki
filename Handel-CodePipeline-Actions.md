# Introduction
When Handel-CodePipeline deploys a pipeline, it runs through a series of operations to deploy the pipeline.

The Deploy action consists of the following operations:

1. Check the Handel-CodePipeline file for correctness.
2. Get any required secrets for phases sequentially.
3. Deploy each phase in parallel.
3. Deploy the CodePipeline.

The following sequence diagram illustrates the above operations graphically:

[[/images/handel-codepipeline-deploy-lifecycle-sequence.jpg]]