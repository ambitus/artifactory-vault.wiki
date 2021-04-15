# What is The Vault?
In general, the Vault project was a proof of concept to explore running and using JFrog Artifactory on z/OS. The Vault team explored using Artifactory to store z/OS binaries and objects. The Vault team also built an Artifactory container image that runs on zCX _(Docker on z/OS)_. Note that JFrog only provides Artifactory OSS binaries and container images for x86. As a result, this documentation has been made available publicly to those who wish to use Artifactory on zCX and or use Artifactory to store z/OS assets. Additionally, the zCX __[JFrog Artifactory OSS](https://epwt-www.mybluemix.net/software/support/trial/cst/programwebsite.wss?siteId=1265&h=null&p=null)__ Docker image has been made available to pull from the __[IBM Z Curated Container Registry](https://epwt-www.mybluemix.net/software/support/trial/cst/programwebsite.wss?siteId=1208&tabId=3191&p=null&h=null)__. 
> :warning: _The __IBM Z Curated Container Registry__ is currently offered through Early Access Program._

```console
$ docker pull icr.io/ibmz/jfrog-artifactory-oss:<version>
```

&nbsp;

# What is JFrog Artifactory?
Put simply, JFrog Artifactory is just a safe and secure place to store binaries and other large objects. Some of the key benefits of using JFrog Artifactory include:
* Storage of artifacts is __[checksum](https://www.jfrog.com/confluence/display/JFROG/Checksum-Based+Storage)__ based.
* Artifactory's permissions are highly configurable and granular.
* Metadata can be attached to Artifacts for easy retrieval.
* Artifactory is optimized for storing binaries and other large objects.
* Uploads to Artifactory and downloads from Artifactory have been observed to be fast.
* Artifactory can be used for a number of different use cases.
* There are a variety of ways to interface with Artifactory:
  * __Web UI__
  * __[REST client](REST+API)__
  * __Artifactory plugin for Jenkins__
    * __[Jenkins Configuration](Jenkins-Configuration)__
    * __[Jenkinsfile Configuration](Jenkinsfile-Configuration)__
  * __[Artifactory Helpers Groovy scripts](Artifactory-Helpers)__
  * __[JFrog CLI](https://jfrog.com/blog/use-file-specs-in-your-cicd-to-get-full-control-of-your-artifacts/)__ _(Unavailable on z/OS Currently. Go runtime is required.)_

&nbsp;

# How Can I Start Experimenting With Artifactory on zCX?
Pull the __[JFrog Artifactory OSS](https://epwt-www.mybluemix.net/software/support/trial/cst/programwebsite.wss?siteId=1265&h=null&p=null)__ image from the __IBM Z Curated Container Registry__, and get an Artifactory container running on zCX in seconds.

* __Pull__
  ```console
  $ docker pull icr.io/ibmz/jfrog-artifactory-oss:<version>
  ```
* __Run__
  ```console
  $ docker run --name artifactory -p 8081:8081 -d icr.io/ibmz/jfrog-artifactory-oss:<version> 
  ```

&nbsp;

# How do I set up Artifactory on zCX for Production use?
* You Should have fundamental knowledge about how to use _Docker_.
> _Put simply, zCX is just Docker for z/OS. Before you do anything with zCX it is highly suggested that you get up to speed on Docker if you have not done so already. Take the __[Docker Essentials: A Developer Introduction](https://cognitiveclass.ai/courses/docker-essentials)__ course to get up to speed._
* You will need a zCX appliance on the machine that you wish to run Artifactory on. 
> _You should contact a system administrator for the machine that you wish to run Artifactory on to help you provision and get access to or provision a zCX appliance. Alternatively, You can do this yourself if you are able to do so._
* Pull __[JFrog Artifactory OSS](https://epwt-www.mybluemix.net/software/support/trial/cst/programwebsite.wss?siteId=1265&h=null&p=null)__ from the __IBM Z Curated Container Registry__.
> ``` console
> $ docker pull icr.io/ibmz/jfrog-artifactory-oss:<version>
> ```
* You will need to be able to configure Artifactory to use an external __[PostgreSQL database](PostgreSQL)__.
> _By default Artifactory utilizes an embedded Derby database, which is __NOT__ suggested for production use._

> _Both Artifactory and PostgreSQL need to run in containers on zCX._

> ___PostgreSQL__ is also available to pull from the __IBM Z Curated Container Registry__. `docker pull icr.io/ibmz/postgres:<version>`_
* Create docker volumes to use for Artifactory and PostgreSQL's persistent storage.
> ```console
> $ docker volume create artifactory-data
> artifactory-data
> $ docker volume create postgres-data
> postgres-data
> ```
* __Put Artifactory and PostgreSQL Behind [SSL/TLS](SSL)__
> _In production, both the Artifactory container and the PostgreSQL container need to be exposed over HTTP. By default, both Artifactory and PostgreSQL are exposed using unencrypted HTTP. It is highly recommended that you enable SSL/TLS encryption for both Artifactory and PostgreSQL to mitigate the risk of a man in the middle attack. Additionally, it is highly recommended that you you enable SSL certificate verification everywhere to avoid the risk of being spoofed by malicious Artifactory and PostgreSQL services pretending to be your production Artifactory and PostgreSQL services._
* __[Additional Production Considerations](Additional-Production-Considerations)__
* __Maintenance:__
  * __[PostgreSQL Version Upgrades](PostgreSQL-Version-Upgrades)__