The plugin will automatically force the project version to follow the [Semantic Versioning](https://semver.org/) guidelines.

In order to configure the version, you need to define it before the plugin apply. If you don't assign a version, _**0.1.0**_ will be assigned by default and a warning will be displayed. The root project version is used if you don't define a version on a subproject.

The following example will generate project version _**1.2.3-SNAPSHOT**_ or _**1.2.3**_ if your run your gradle commands with _**-PSNAPSHOT=false**_

    version = '1.2.3'
    apply plugin: 'com.jdroid.XXXX'

## Environment Configuration

###### Version Classifier

The version classifier. The default value is **'SNAPSHOT'** if the **SNAPSHOT** property is **true**

    VERSION_CLASSIFIER = 'free'

###### Snapshot

Whether the version classifier should be **SNAPSHOT** or not. The default value is **true**

    SNAPSHOT = false

###### Local

Whether the version classifier should include **LOCAL** or not. The default value is **false**

    LOCAL = true

###### Version Timestamp

Whether the version classifier should include a timestamp or not. The default value is **false**

    VERSION_TIMESTAMP_ENABLED = true

## Tasks

[[Increment Version Tasks]]

[[Print Version Task]]