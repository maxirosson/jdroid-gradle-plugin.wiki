Add Maven Central as buildscript repository

    buildscript {
      repositories {
        mavenCentral()
      }
    }

Add the following buildscript dependency

    buildscript {
      dependencies {
        classpath 'com.jdroidframework:jdroid-gradle-plugin:X.Y.Z'
      }
    }

Replace all the X.Y.Z by the [latest jdroid gradle plugin version](https://github.com/maxirosson/jdroid-gradle-plugin/releases/latest)