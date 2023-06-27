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
