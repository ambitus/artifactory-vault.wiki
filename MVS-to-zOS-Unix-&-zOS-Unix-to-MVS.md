> _This guide focuses on getting datasets into a state where they can get uploaded to Artifactory, and to get downloaded artifacts into datasets. This guide illustrates how to move entities between MVS and z/OS Unix using the cp command. You may or may not need to specify any flags for your cp commands, but if you do, you can use the __[cp command documentation](https://www.ibm.com/support/knowledgecenter/SSLTBW_2.2.0/com.ibm.zos.v2r2.bpxa500/cp.htm)__ to figure out what flags you need. If you have trouble with the allocate command for allocating datasets on MVS, the __[allocate command documetation](https://www.ibm.com/support/knowledgecenter/SSLTBW_2.2.0/com.ibm.zos.v2r2.ikjc500/dup0009.htm)__ may be helpful._ 

> ☑️ __Prerequisites:__
> * you know how to upload entities to, and how to download entities from Artifactory. 

&nbsp;

## Getting a dataset into Artifactory
* Use the `cp` command to get the dataset into z/OS Unix.
```console
$ cp -<copy mode> "//'<dataset to copy from MVS>'" \
>    <path to where you want to store all of the entities copied from the dataset>
```
* Now that these entities are on z/OS Unix, they can be uploaded to Artifactory.

&nbsp;

## Getting entities stored in Artifactory into a dataset.
* Allocate a dataset on MVS if needed. _(It is up to you to know what properties need to be specified for the allocated dataset)_
```console
$ tso "allocate dsname('<Arbitrary name for dataset>') <dataset properties>"
```
* Once the files are downloaded from Artifactory, run the `cp` command to copy the files to a dataset.
```console
$ cp -<copy mode>  <path to where entities are located on z/OS Unix>/* "//'<target dataset>'"
```