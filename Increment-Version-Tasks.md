## Task Description

These three tasks increments the app version on your build.gradle using [Semantic Versioning guidelines](http://semver.org/) and commits the changes to git.

## Task Configuration

    jdroid {
      versionMajor = 1
      versionMinor = 0
      versionPatch = 0
    }

|Property       |Description    |Default Value  |
| ------------- | ------------- | ------------- |
|versionMajor|Major version number|null|
|versionMinor|Minor version number|null|
|versionPatch|Patch version number|null|

## Task Execution

    gradle incrementMajorVersion
    gradle incrementMinorVersion
    gradle incrementPatchVersion
