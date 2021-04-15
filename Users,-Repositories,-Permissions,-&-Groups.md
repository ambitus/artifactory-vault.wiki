> _Ensure that you are logged in as an Admin to the Artifactory UI of the Artifactory service that you want to setup __Users, Repositories, Permissions, and Groups__ for._
> * `http://<artifactory server>/artifactory/webapp/#/home`

> ⚠️ _This guide is applicable for __Artifactory OSS version 6.x__._

&nbsp;

# Users
> _In order for one to use Artifactory, one must have a __userid__ on Artifactory. This section explains how to create a __User__ in Artifactory_
* Click on __Admin__ on the far left menu to open all of the administrative settings.
* From the menu of administrative settings, click on __Users__ under the __Security__ section.
* From the __Users Management__ page, click on the __New__ button located in the top right-hand corner.
* From the __Add New User__ page, configure the following:
  * __User Name__ _(required)_
  * __Email Address__ _(required)_
  * High Level Permissions _(optional. Check the desired checkboxes below the "User Name" and "Email Address" fields to configure these permissions)_
  * __Password__  _(required unless the "Disable Internal Password" checkbox above this field is checked.)_
  * Related Groups _(optional)_
  * User Permissions _(optional, these are more advanced options)_
* When done configuring the __User__, click the green button labeled __Save__ on the bottom right-hand corner.

&nbsp;

# Repositories
> _In order to store artifacts in Artifactory, one must first have a __Repository__ that they can use to store those artifacts in. This guide explains how to create a __Repository__ in Artifactory._

> _Note that you can create __Local__, __Remote__, __Virtual__, and __Distribution__ Repositories. This guide only covers how to create a __Local__ Repository. See the __[JFrog Repository Management](https://www.jfrog.com/confluence/display/JFROG/Repository+Management)__ documentation for details on the other repository types._
* Click on __Admin__ on the far left menu to open all of the administrative settings.
* From the menu of administrative settings, click on __Local__ under the __Repositories__ section.
* From the __Local Repositories__ page, click on the __New__ button located in the top right-hand corner.
* From the __New Local Repository__ page, select a __Package Type__ from the pop-up. Select a Package type that best fits the type of artifacts that you will be storing in the Repository.
* Fill the rest of the following fields on the __New Local Repository__ page _(Don't worry about the __Advnaced__ and __Replications__ configuration unless you need them. They are not covered in this wiki, and they are optional.)_:
  * __Repository Key__ _(required)_
  * Repository Layout _(optional)_
  * Public Description _(optional)_
  * Internal Description _(optional)_
  * Include Patterns _(optional)_
  * Exclude Patterns _(optional)_
* When done configuring the __Repository__, click the green button labeled __Save & Finish__ on the bottom right-hand corner.

&nbsp;

# Permissions
> _Unless a User is an Admin, they will need __Permissions__ configured giving them access to __Repositories__._
* Click on __Admin__ on the far left menu to open all of the administrative settings.
* From the menu of administrative settings, click on __Permissions__ under the __Security__ section.
* From the __Permissions Management__ page, click on the __Add New Permission__ button located in the top right-hand corner.
* From the __New Permission__ page, you must at a bare minimum, give the __Permission__ and name, and add __at least one Repository__. However, you may configure multiple __Repositories, Users, and Groups__ for any given Permission. To add __Repositories, Users, and Groups__ to a Permission, move the entities that you want to add to the Permission from the big box on the left to the big box on the right. Note that all of the configuration options available are not covered in this wiki. Only the configuration options that are required or most common are covered in this wiki.
* When done configuring the __Permission__, click the green button labeled __Save & Finish__ on the bottom right-hand corner.

&nbsp;

# Groups
> _Groups are just groups of Users. Groups are useful for grouping Users together according to their roles and responsibilities, where each User needs to have the same __Permissions__. This means that __Permissions__ can be configured at the __Group__ level rather than individually for each __User__. Below are the instructions for setting up a __Group.___
* Click on __Admin__ on the far left menu to open all of the administrative settings.
* From the menu of administrative settings, click on __Groups__ under the __Security__ section.
* From the __Groups Management__ page, click on the __New__ button located in the top right-hand corner.
* From the __Add New Group__ page, configure the following:
  * __Group Name__ _(required)_
  * Description _(optional)_
  * Check "Automatically Join New Users to this Group" _(optional)_
  * Check "Admin Privileges"  _(optional)_
  * Move any/all Users that you want in this group from the big box on the left to the big box on the right.
* Once you are done configuring the Group, click the green button labeled __Save__ on the bottom right-hand corner.