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

Replace all the X.Y.Z by the [latest jdroid version](https://github.com/maxirosson/jdroid/releases/latest)