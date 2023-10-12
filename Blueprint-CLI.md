```
@caws-blueprint-util/blueprint-cli
```
The blueprint cli exposes useful tooling to help manage and work with your blueprint.

## Image upload tool

We support a tool that enables the users to upload their own image to an S3 bucket in their account and then distribute that image publicly behind CloudFront by running a simple command.

The tool takes an image path in the local storage (and optional bucket name) as input, and returns the URL to the image that is publicly available. The first time this is run per bucket, it creates a new distribution, so the image may take a few minutes to become available.

To use the tool, make sure you have installed the blueprint cli or upgrade to the latest version.

```
yarn up @caws-blueprint-util/blueprint-cli
```

Then run
```
<<switch into your preferred aws account>>
yarn blueprint upload-image-public <<./path/to/your/image>> <optional: optional-bucket-name>
```

A URL to your image will be generated. However, the URL may not be available immediately as it requires some time for the CloudFront distribution to be deployed. Check the distribution status to get the latest deployment status.

## Snapshot converter

The snapshot converter tool allows blueprint authors to generate blueprint assessment objects based on existing snapshot configurations of that blueprint and some user-defined configurations.

To run the converter, run the following command at the root of the blueprint folder:
```
yarn blueprint:snapshot-converter
```

If the converter is ran for the first time, it will first create the following directory: `/src/snapshot-assessment-converter/config`, and then generate the following three files in that directory:
- `/src/snapshot-assessment-converter/config/minimal.json`: the smallest valid blueprint assessment object
- `/src/snapshot-assessment-converter/config/full.json`: a blueprint assessment object that has all the fields filled out
- `/src/snapshot-assessment-converter/config/user-defined-assessment-configuration.json`: a sample user-defined configuration file, default to be identical to `minimal.json`

The output blueprint assessment objects can be found in the following location:
- `/src/snapshot-assessment-converter/assessments/assessment-objects.json`

The authors can modify `user-defined-assessment-configuration.json` directly to add their own configurations, and then run the command again to update the output assessment objects.

The output json file will contain a list of assessment objects.

### Appendix

#### Minimal blueprint assessment object

```
{
  "spaceName": "sample-space-name",
  "name": "sample-assessment-name",
  "blueprintName": "sample-blueprint-name",
  "schedule": {
    "scheduleType": "ONCE"
  },
  "timeoutInMinutes": 60,
  "stepConfigurations": {
    "createStep": {
      "assessmentProjectName": "sample-assessment-project-name"
    }
  }
}
```

#### Full blueprint assessment object (i.e., all fields are filled out)

```
{
  "spaceName": "sample-space-name",
  "name": "sample-assessment-name",
  "blueprintName": "sample-blueprint-name",
  "blueprintVersion": "sample-blueprint-version",
  "schedule": {
    "scheduleType": "ONCE",
    "cronSchedule": "0 * * * *"
  },
  "timeoutInMinutes": 60,
  "stepConfigurations": {
    "createStep": {
      "assessmentProjectName": "sample-assessment-project-name",
      "blueprintOptionsOverrides": {}
    },
    "workflowsStep": {
      "timeoutInMinutes": 60,
      "verifyWorkflowsExist": [
        {
          "workflowNameRegex": "[(A-Z)(a-z)]",
          "expectedCount": 1
        }
      ],
      "verifyWorkflowRunsSucceed": [
        {
          "workflowNameRegex": "[(A-Z)(a-z)]",
          "expectedCount": 1
        }
      ]
    },
    "cleanupStep": {
      "timeoutInMinutes": 60,
      "cleanupWorkflows": [
        {
          "workflowNameRegex": "[(A-Z)(a-z)]"
        }
      ]
    },
    "devEnvironmentStep": {
      "devEnvironmentConfigurations": [
        {
          "sourceRepositoryRegex": "[(A-Z)(a-z)]",
          "sourceBranchName": "sample-source-branch-name",
          "alias": "sample-alias",
          "instanceType": "dev.standard1.medium",
          "inactivityTimeoutMinutes": 60,
          "ides": [
            {
              "name": "Cloud9",
              "runtime": "public.ecr.aws/q6e8p2q0/cloud9-ide-runtime:latest"
            }
          ],
          "persistentStorage": 16,
          "startDevEnvironmentOnCreate": true,
          "validateDevEnvironment": [
            {
              "validateDevEnvironment": true,
              "validatePostStartEvents": true
            }
          ]
        }
      ]
    }
  }
}
```
