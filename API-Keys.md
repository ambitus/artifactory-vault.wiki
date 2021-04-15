# How to Generate API Keys for Authentication and Authorization With Artifactory

> ⚠️ _This guide is applicable for __Artifactory OSS version 6.x__._

The two methods for authenticating with Artifactory are __Username/Password__ authentication, and __API Key__ authentication. The following are the main reasons why one may want to use API Key authentication over Username/Password authentication:
* Increased security
* The __[Artifactory Helpers](Artifactory-Helpers)__ Groovy scripts require API Key authentication.

&nbsp;

## Generate an API Key for Artifactory on zCX

* Login to the Artifactory UI of your Artifactory server running on zCX using the credentials of the user that you want an API Key for.
  * `http://<host/ip of your artifactory server>/artifactory/webapp/#/home`
* Navigate to the profile page. _(Click your username in the top right-hand corner.)_
* Enter your password in the __Current Password__ field and click the big green button labeled __Unlock__ to unlock your profile settings.
* Under the __Authentication Settings__ section, click the __Gear Icon__ next to the __API Key__ field to generate your API Key.
* Artifactory should have generated an API Key for you. Now you can copy that API Key from the __API Key__ field and use it to Authenticate with Artifactory.