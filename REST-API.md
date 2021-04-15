# How to Use Artifactory's REST API Directly Using Curl
> _Ensure that you have access to an Artifactory service, and that you have access to a repository where you have __read/write permission__ within that Artifactory service before you begin._

> ⚠️ It is highly recommended that you are always verifying Artifactory's __CA Certificate__. See the __[CA Certificates](CA-Certificates#curl)__ wiki if your Artifactory service uses an internal/self-signed SSL certificate to learn how to include the CA Certificate associated with your internal/self-signed SSL certificate in your HTTP/REST calls to Artifactory using curl to verify the certificate.

&nbsp;

## Upload Artifacts

> _Ensure that you have an artifact to upload to Artifactory, and that you have access to a repository where you have __write permission__ in Artifactory._
### Generate Checksums (Optional, but highly recommended.)
> _You do not have to generate checksums for your artifacts, but it is highly recommended that you do. Generating checksums for your artifacts before uploading them to Artifactory enables Artifactory to verify that the artifact that it receives is the same exact one that you uploaded. Matching checksums are an indication that both artifacts are identical. This is an additional layer of security that ensures that nothing happened to the artifact in transit. See the __JFrog [Checksums](https://www.jfrog.com/confluence/display/JFROG/Checksum-Based+Storage) documentation for more details.___

* From a command prompt, ensure that you are in the directory where the artifact you want to upload to Artifactory lives.
* Use a __hash generation utility__ to generate a __SHA1__, __SHA256__, and __MD5__ checksum for the the artifact that you want to upload to Artifactory.
  * __[Generating Checksums on Windows, Mac, and Linux](https://www.nextofwindows.com/5-ways-to-generate-and-verify-md5-sha-checksum-of-any-file-in-windows-10)__
  * __Generating Checksums on the z/OS file system:__
    * __SHA1:__ `USERNAME@MACHINE ~ > sha1 <file name>`
    * __SHA256:__ `USERNAME@MACHINE ~ > sha256 <file name>`
    * __MD5:__ `USERNAME@MACHINE ~ > md5 <file name>`
### Perform Upload

* Ensure that you are in the directory where the artifact that you want to upload to Artifactory lives.

* Use the following template to upload an artifact __WITHOUT__ checksums. ❌ _(Not recommended)_
```console
$ curl -u <username>:<password> \
>      -T <name of file you want to upload> \
>      "http://<artifactory host/ip>/artifactory/<repository>/<desired artifact name>"
```

* Use the following template to upload an artifact __WITH__ checksums. ✔️ _(recommended)_
```console
$ curl -u <username>:<password> \
>      -T <name of file you want to upload> \
>      -H "X-Checksum-Sha1:<SHA1 checksum for file you want to upload>" \
>      -H "X-Checksum-Sha256:<SHA256 checksum for file that you want to upload>" \
>      -H "X-Checksum-Md5:<MD5 checksum for file that you want to upload>" \
>      "http://<artifactory host/ip>/artifactory/<repository>/<desired artifact name>"
```

&nbsp;

## Download Artifacts
> _Ensure that you have an artifact in Artifactory to download, and that you __at least__ have __read permission__ for the repository where that artifact lives in before you begin._

### Perform Download

* Ensure that you are in the directory that you want to download the artifact from Artifactory to.
* Use the following template to download the artifact:
```console
$ curl -u <username>:<password> \
>      -O "http://<artifactory host/ip>/artifactory/<repository>/<artifact name>"
```

### Get Metadata About The Artifact
> _This section explains how to get the metadata associated with an artifact stored in Artifactory. The main reason you might want to do this is because the artifact's checksums are included in this metadata. Therefore, you can generate checksums for the artifact after you download it, and then compare the checksums you generated to the ones included in the metadata to verify that nothing happened to the artifact in transit. Matching checksums indicate that the downloaded artifact is identical to the corresponding artifact that is stored in Artifactory._
* Use the following template to get the metadata about the artifact that you just downloaded:
```console
$ curl -u <username>:<password> \
>      -I "http://<artifactory host/ip>/artifactory/<repository>/<artifact name>"
```

&nbsp;

## Authentication Methods
> _This section explains how to use the two authentication methods that one can use to Authenticate with Artifactory using Artifactory's REST API directly._

### Username/Password

* __Username/Password__ authentication is used in all of the previous examples using `-u <username>:<password>`.
```console
$ curl -u <username>:<password> \
>      -T <name of file you want to upload> \
>      "http://<artifactory host/ip>/artifactory/<repository>/<desired artifact name>"
```

### API Key

* You may want to use __API Key__ authentication instead of __Username/Password__ authentication with Artifactory for a number of reasons _(e.g. Increased security)_. You can authenticate with Artifactory using an API Key by removing the `-u <username>:<password>`, and replacing it with `-H "X-JFrog-Art-Api:<your api key>"`. For more details on API Keys and how to generate them, see the __[API Keys](API-Keys)__ wiki.
```console
$ curl -H "X-JFrog-Art-Api:<your api key>" \
>      -T <name of file you want to upload> \
>      "http://<artifactory host/ip>/artifactory/<repository>/<desired artifact name>`
```