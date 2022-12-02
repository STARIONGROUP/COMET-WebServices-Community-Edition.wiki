## Development Environment

The COMET Services are developed using Visual Studio 2019. The COMET Webservices contain multiple projects that target `net472`. `net472` is not yet a part of Visual Studio, the **.NET Framework 4.7.2 Developer pack** needs to be downloaded from the Microsoft website and installed. It is listed [here](https://www.microsoft.com/net/download), or can be downloaded directly from [here](https://www.microsoft.com/net/download/thank-you/net472-developer-pack).

> It may be that the **.NET Framework 4.7.2 Developer pack** needs to be separately installed as well.

The following tools are used by the RHEA development team:

  - Visual Studio 2019 Professional (Community Edtion will work as well)
  - Resharper Ultimate 2018.1.3 or later
  - Git Extensions
  - Docker

## Build

The COMET Web Services solution contains three *build* configurations:

  - test: used to test against the [[Integration Test Suite]] on the [test database docker container](https://hub.docker.com/r/rheagroup/cdp4-test-database-community-edition/)
  - debug: used while developing new features
  - release: used to create a build for release

## Release

**LAST STEP IS CREATING AND PUSHING THE DOCKER CONTAINER. DON'T FORGET THAT!!!**
[Link to dockerize Wiki](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition/wiki/Dockerize)

In order to create a new release of the COMET Web Services the following steps need to be taken.

  1. Make sure the version numbers are incremented when components have changed; the project makes use of [SEMVER](https://semver.org/). The version of the CDP4WebServer project shall be equal or higher than the highest version of any of it's project dependencies.
  1. Verify correctness of fixes using the test build configuration and the [[Integration Test Suite]]
  1. Build the solution in release mode
  1. Remove any unnecessary localization dlls
  1. Archive the contents of the `CDP4-WebServices-Community-Edition\CDP4WebServer\bin\Release\net472` folder using ZIP and name the zip file: `COMETWebServices-MAJOR.MINOR.PATCH.zip`, according to SEMVER and the versioning scheme explained above.
  1. Publish the CDP4Webserver.IIS project in release mode. Make sure that:
     1. The Configuration is 'Release'
     1. All existing files will be deleted during publishing
     1. The publication is precompiled.
  1. Remove any unnecessary localization dlls from the `CDP4-WebServices-Community-Edition\CDP4WebServer.IIS\bin\app.publish\bin` folder.
  1. Archive the contents of the `CDP4-WebServices-Community-Edition\CDP4WebServer.IIS\bin\app.publish` folder using ZIP and name the zip file: `COMETWebServices-IIS-MAJOR.MINOR.PATCH.zip`, according to SEMVER and the versioning scheme explained above.
  1. Compute the SHA256 hash of the zip archives
  1. Create a tag (MAJOR.MINOR.PATCH) on the Git repository and push this to GitHub. The tag shall be the version number according to SEMVER and the versioning scheme explained above.
  1. Via the GitHub web-ui `draft a new release` referencing the tag and set the `release title` to `Version MAJOR.MINOR.PATCH`. The description of the release shall mention the updates referencing the GitHub issue numbers.
  1. Upload the ZIP archives to the drafted release, add the previously computed SHA256 hashes to the release notes
  1. Save the new release
  1. Update any installation documentation on the Wiki to reflect version changes and potential updated installation instructions

**LAST STEP IS CREATING AND PUSHING THE DOCKER CONTAINER. DON'T FORGET THAT!!!**
[Link to dockerize Wiki](https://github.com/RHEAGROUP/COMET-WebServices-Community-Edition/wiki/Dockerize)
