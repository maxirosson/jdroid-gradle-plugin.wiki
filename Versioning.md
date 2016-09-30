The plugin will automatically generate the project version following the semantic versioning guidelines.

In order to configure the version, you need to define 3 properties before the plugin apply. 

The following example will generate project version _**1.2.3-SNAPSHOT**_ or _**1.2.3**_ if your run your gradle commands with _**-PSNAPSHOT=false**_

    ext.VERSION_MAJOR = 1
    ext.VERSION_MINOR = 2
    ext.VERSION_PATCH = 3

    apply plugin: 'com.jdroid.XXXX'

## Environment Configuration

###### Major Version

The major version number. The default value is **1**

    VERSION_MAJOR = 1

###### Minor Version

The minor version number. The default value is **0**

    VERSION_MINOR = 1

###### Patch Version

The patch version number. The default value is **0**

    VERSION_PATCH = 1

###### Version Classifier

The version classifier. The default value is **'SNAPSHOT'** if the **SNAPSHOT** property is **true**

    VERSION_CLASSIFIER = 'free'

###### Snapshot

Whether the version classifier should be **SNAPSHOT** or not. The default value is **true**

    SNAPSHOT = false

## Tasks

[[Increment Version Tasks]]

[[Print Version Task]]