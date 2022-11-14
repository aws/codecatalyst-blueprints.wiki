### Image uploading tool

We support a tool that enables the users to upload their own image to an S3 bucket in their account, and the image is hosted publicly on CloudFront distribution, all be done in one command.

The tool takes an image and a bucket name as input, and returns the URL to the image that is publicly available.

To use the tool, from the repo root:

`cd packages/utils/blueprint-cli/`

Then run

`yarn blueprint uploadImagePublicly <path to image> <optional: bucket name>`
