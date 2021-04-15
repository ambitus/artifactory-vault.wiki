> _This guide assumes that you want to interface with Artifactory using a Jenkinsfile._

> ☑️ __Prerequisites:__
> * __JFrog Artifactory server__
> * __Artifactory repository__
> * __Artifactory user__ 
> * __Permissions__ giving the user that you want to use to interface with Artifactory from Jenkins permission to modify a JFrog Artifactory repository
> * __Artifactory plugin__ installed on Jenkins
> * Artifactory server configured in Jenkins at __"Manage Jenkins/Configure System"__

&nbsp;

# How to Configure Your Jenkinsfile

If the infrastructure is all setup, you can move forward with configuring your __Jenkinsfile__:

* Define the __Artifactory server__ 

  > _define at the top of your __Jenkinsfile__._
  
  ```groovy
  def server = Artifactory.server '<your artifactory server ID>'
  ```
  
 * Define an __upload specification__ 
 
   > _define as an environment variable inside the environment section of your __Jenkinsfile__._
 
   ```groovy
   UPLOAD_SPEC = """{
       "files": [
           {
               //MANDATORY: file(s) from the Jenkins server that you want to upload to Artifactory
               "pattern": "dir/<file(s)>",
               
               //OPTIONAL: used to apply filters to results when downloading file(s) from Artifactory later
               "props" : "key1=value1;key2=value2",
               
               //MANDATORY: place you want to put the file(s) inside Artifactory
               "target": "artifactory-repository/dir/"
           }
       ]
   }"""
   ```
   
 * Define a __download specification__
 
   > _define as an environment variable inside the environment section of your __Jenkinsfile__._
 
   ```groovy
   DOWNLOAD_SPEC = """{
       "files": [
           {
               //MANDATORY: file(s) that you want to download from Artifactory 
               "pattern": "artifactory-repository/<file(s)>", 
               
               //OPTIONAL: apply a filter when downloading file(s) from Artifactory
               //NOTE: the file(s) you want must have these props
               "props" : "key1=value1;key2=value2",
               
               //MANDATORY place you want to put the downloaded file(s) on Jenkins server
               "target": "dir/" 
           }
       ]
   }"""
   ```
   
* Define a __stage__ in your pipeline where you upload file(s) to Artifactory using your __upload specification__

  ```groovy
  stage('upload file(s) to Artifactory') {
      steps {
          echo 'Uploading file(s) to Artifactory'
          script {
              server.upload uploadSpec //PERFORM UPLOAD
          }
      }
  }
     ```
     
* Define a __stage__ in your pipeline where you download files from Artifactory using your __download specification__.

  ```groovy
  stage('download file(s) from Artifactory') {
      steps {
          echo 'Downloading file(s) from Artifactory'
          script {
              server.download spec: downloadSpec //PERFORM DOWNLOAD
          }
      }
  }
  ```
     
* Run a Jenkins build and fix any errors in your Jenkinsfile that may have caused the build to fail.

* After the Jenkins build is complete, check the console output and the Artifactory repository from the Artifactory UI to verify that all of the new Artifactory specific operations were successful. If you get any unusual __SSL protocol__ errors, please see the the __[Jenkins Configuration](Jenkins-Configuration)__ wiki.

&nbsp;

> _If you wish to do more __advanced__ things with your file specifications, view the JFrog Artifactory documentation on file specifications __[here](https://www.jfrog.com/confluence/display/JFROG/Using+File+Specs)__._