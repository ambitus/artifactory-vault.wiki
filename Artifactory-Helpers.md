The __[Artifactory Helpers Scripts](../tree/master/artifactory-helper-scripts)__ provided in this repository are adapted from the __[IBM DBB Artifactory Helpers Scripts](https://github.com/IBM/dbb/tree/master/Build/PublishLoadModules)__ to completely decouple these scripts from __IBM DBB__. These scripts help reduce the extra noise and complexity of using Artifactory's __[REST API](REST-API)__ directly _(e.g. Checksum Verification)_. These scripts might serve as a good alternative to using Artifactory's __REST API__ directly with curl.

## Dependencies

* The Artifactory Helpers have a number of version-specific dependencies in the form of jar files
* You can find these in the [dependencies](../tree/master/artifactory-helper-scripts/dependencies) folder

## build.sh

* This script automates the entire process of uploading and downloading artifacts, including:
  * Copying files to and from MVS
  * Compressing files into a tar before upload
  * Extracting files from a tar after download
  * Calling `UploadArtifact.groovy` and `DownloadArtifact.groovy`
  * Defining necessary environment variables
* **You will need to update the variables under the `# Artifactory Variables` section**
  * The `ARTIFACTORY_TOKEN` variable should be set in your environment manually

## UploadArtifact.groovy

* This script calls the ArtifactoryHelpers publish method to upload artifacts
* Required environment variables:
  * `ARTIFACTORY_URL`
  * `ARTIFACTORY_TOKEN`
  * `ARTIFACTORY_REPO`
  * `ARTIFACTORY_UPLOAD`
  * `ARTIFACTORY_UPLOAD_TARGET`

## DownloadArtifact.groovy

* This script calls the ArtifactoryHelpers download method to download artifacts
* Required environment variables:
  * `ARTIFACTORY_URL`
  * `ARTIFACTORY_TOKEN`
  * `ARTIFACTORY_REPO`
  * `ARTIFACTORY_DOWNLOAD_TARGET`
  * `ARTIFACTORY_REMOTE_ARTIFACT`

## ArtifactoryHelpers.groovy

* This class provides the logic to interact with Artifactory using REST - it is used by `UploadArtifact.groovy` and `DownloadArtifact.groovy`
* It provides 3 helpers:
  * Publishing a file on zFS to an Artifactory repository
  * Downloading a remote file from Artifactory repository to zFS
  * Retrieve the latest uploaded artifact from a remote path in Artifactory