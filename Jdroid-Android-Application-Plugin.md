## Setup

Follow these instructions:

[[Common Gradle Setup]]

Add the following line to your `build.gradle`:

    apply plugin: 'com.jdroid.android.application'

NOTE: You don't need to include the Google Android Gradle plugin, because it is already included by the Jdroid Gradle Plugin

## Tasks

[[Build Script Dependencies Task]]

## Versioning

[[Versioning]]

The plugin will automatically generate the version code and version name (in the case of an application project) and the library version (in the case of an android library project) following some best practices. You can read more about this [here](https://medium.com/@maxirosson/versioning-android-apps-d6ec171cfd82).

In order to configure the version, you need to define 4 properties before the plugin apply. 

The following example will generate the version name "1.2.3-SNAPSHOT" and version code "150010203" in the case of an application project or the version "1.2.3-SNAPSHOT" in the case of an android library project.

    ext.VERSION_MAJOR = 1
    ext.VERSION_MINOR = 2
    ext.VERSION_PATCH = 3
    ext.VERSION_CLASSIFIER = "SNAPSHOT"

    apply plugin: 'com.jdroid.android.application'
    // or apply plugin: 'com.jdroid.android.library'