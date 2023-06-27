```
@caws-blueprint-util/blueprint-cli
```
The blueprint cli exposes useful tooling to help manage and work with your blueprint.

## Image upload tool

We support a tool that enables the users to upload their own image to an S3 bucket in their account and then distribute that image publicly behind CloudFront by running a simple command.

The tool takes an image (and optional bucket name) as input, and returns the URL to the image that is publicly available. The first time this is run per bucket, it creates a new distribution, so the image may take a few minutes to become available.

To use the tool, make sure you have installed the blueprint cli or upgrade to the latest version.

```
yarn up @caws-blueprint-util/blueprint-cli
```

Then run
```
<<switch into your preferred aws account>>
yarn blueprint upload-image-public <<./path/to/your/image>> <optional: optional-bucket-name>
```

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
