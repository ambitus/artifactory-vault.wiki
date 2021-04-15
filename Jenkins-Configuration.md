> _Note that Jenkins configuration requires that you have __admin privileges__. If you are unable to complete the following steps, that means that you do not have sufficient privileges. In that case you will need to contact an admin to help you._

> :warning: _Note that you may need to have the following __Java Configuration__ configured on your Jenkins agent __(https://\<your jenkins server\>.com/computer/\<your agent\>/configure)__ to avoid potential __SSL protocol errors__ that can occur once you start using Artifactory in Jenkins. Note that this may only be applicable to __IBM Java__ and or __z/OS UNIX Jenkins agents__. If you do not encounter any SSL protocol errors, and your Jenkins agent is able to successfully interface with Artifactory, you can disregard this information._
> * ___JavaPath:__ `/path/to/folder/where/java/executable/lives`_
> * ___JVM options:__ `-Djava.io.tmpdir=/u/<user that hosts jenkins agent>/jenkins/tmp -Dfile.encoding=ISO8859-1 -Xnoargsconversion -Dhttps.protocols=TLSv1.2 -Djdk.tls.client.protocols=TLSv1.2 -Dcom.ibm.jsse2.overrideDefaultTLS=true -Dcom.ibm.jsse2.overrideDefaultProtocol=TLSv1.2`_
> * ___Prefix Start Agent Command:__ `export JAVA_HOME=/path/to/folder/where/java/executable/lives && export IBM_JAVA_ENABLE_ASCII_FILETAG=ON && . /u/<userid>/.profile && `_

&nbsp;

## How to link Your Artifactory Server to Jenkins (Credential Plugin) ✔️ SUGGESTED METHOD
* Ensure that you have a __repository__ on your Artifactory server and a __user__ with permission to read and or write to that repository.
* Ensure that you have the __Artifactory plugin__ installed in Jenkins.
* Create a new __Global Credential__ at `https://<Your Jenkins Server>/credentials/store/system/domain/_/newCredentials` 
>  _:warning: Choose __ONE__ of the Authentication methods below. You can authenticate with Artifactory in one of two ways:_
> * ___Username and Password___
> * ___Username and [API Key](API-Keys)___

  * __Username and Password Credentials:__
    * __Kind:__ Leave as "Username and Password"
    * __Scope:__ Leave as "Global"
    * __Username:__ Use your Artifactory username
    * __Password:__ Use your Artifactory password _(Use your __API Key__ if using API Key authentication)_
    * __ID:__ Arbitrary, used to reference this credential
    * __Description:__ Optional. Add a description if you like.

&nbsp;

* In Jenkins, navigate to the __Manage Jenkins/Configure System__ page.
* Locate the __Artifactory__ section.
* If you __DON'T__ see an empty form, click the button labeled __Add Artifactory Server__ to create a new empty form.
* Select the box labeled __Use the Credentials Plugin__ if it is __NOT__ already selected.
  
> _:warning: If people already have Artifactory servers configured here __WITHOUT__ using the Credential Plugin, do __NOT__ select the check box to switch to using the Credential Plugin because this will break everyone else's Artifactory Server configuration. It is suggested that you collaborate with the people who have configured Artifactory server(s) on the Jenkins server you are working with to switch everyone over to using the Credential Plugin instead._
* Fill out the fields in the empty form as follows:
  * __Server ID:__ Arbitrary, used to reference this Artifactory server 
  * __URL:__ Enter the URL where the Artifactory server you want to use is hosted.
    * `https://<host/ip where artifactory is running>:<port if needed>/artifactory`
  * __Credentials:__ Use the drop-down to select the credentials you created in the previous steps.
* Click __Test Connection__ to verify that everything works.
* Click the button in the left-hand corner that is labeled __Save.__

## Benefits of Using The Credential Plugin For Artifactory Server Configuration
* __One-time setup for admins:__ An admin only has to configure the Artifactory server once. The owner of the credential is responsible for the life-cycle of their credential. If anything about the credential changes, the owner manages these changes. The burden does not have to be on an admin to update credentials that change.
* __Ability to use API Key Authentication:__ Artifactory allows you to authenticate using API Keys, and the Credential Plugin allows you to create _"Secret text"_ credentials where you can store API Keys that you can use for authenticating with Artifactory from Jenkins. 
* __Confidentiality of passwords/API Keys:__ Admins do not need to know your Artifactory password or API Key in order to configure an Artifactory server for you. They only need to know which Jenkins Global credential to use.

&nbsp;

▶️ __Next Step: [Set up your Jenkinsfile to interact with Artifactory](Jenkinsfile-Configuration)__