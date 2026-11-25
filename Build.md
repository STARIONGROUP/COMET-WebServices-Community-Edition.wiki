## Development Environment

The CDP4-COMET WebServices are developed using Visual Studio 2022. The COMET Webservices contains multiple projects that all target `net9.0`.

The following tools are used by the Starion development team:

  - Visual Studio 2022 Professional (Community Edtion will work as well)
  - Resharper Ultimate
  - Git Extensions
  - Docker

## Release

**LAST STEP IS CREATING AND PUSHING THE DOCKER CONTAINER. DON'T FORGET THAT!!!**

[Link to dockerize Wiki](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/wiki/Dockerize)

**A RELEASE CAN ONLY BE MADE AFTER THE LOCAL DOCKER CONTAINER HAS PASSED THE TLS VERIFICATION AND THE INTEGRATION TESTS.** See [Verify the local Docker container](#verify-the-local-docker-container) below.

In order to create a new release of the COMET Web Services the following steps need to be taken.

  1. Make sure the version numbers are incremented when components have changed; the project makes use of [SEMVER](https://semver.org/). The version of the **CometServer** project shall be equal or higher than the highest version of any of it's project dependencies.
  1. Verify correctness of fixes using the test build configuration and the [[Integration Test Suite]]
  1. Build the Docker image locally and verify it, including the TLS connection to PostgreSQL, as described in [Verify the local Docker container](#verify-the-local-docker-container). **If any check or test fails FIX FIRST before you continue**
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
[Link to dockerize Wiki](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/wiki/Dockerize)

## Verify the local Docker container

Before a release is made, and before the image is pushed to Docker Hub, the locally built Docker image must be run and verified. The CI workflows do not cover this: `CodeQuality.yml` checks the TLS connection to PostgreSQL only for the API started with `dotnet run`, and `docker-integration-tests.yml` tests the Docker image without TLS.

The verification uses two scripts in the root of the repository, `docker-build-local.sh` and `docker-verify-tls.sh`, and the [ecss-10-25-annexc-integration-tests](https://github.com/STARIONGROUP/ecss-10-25-annexc-integration-tests) repository checked out next to this repository. Run the scripts from a Linux command line, or from Git Bash on Windows. Docker must be running.

### 1. Build the image locally

```bash
cd COMET-WebServices-Community-Edition
./docker-build-local.sh x.y.z
```

This creates the image `stariongroup/comet-webservices-community-edition:x.y.z` (and `latest`) without pushing it.

### 2. Start the container and verify the TLS connection

```bash
./docker-verify-tls.sh stariongroup/comet-webservices-community-edition:x.y.z ../ecss-10-25-annexc-integration-tests
```

The script:

  1. creates throw-away certificates: a test CA, a wrong CA, and a server certificate for `comet-db`
  1. starts PostgreSQL (`cdp4-test-database-community-edition`) so that it only accepts TLS connections (TLS 1.2 or higher), with its data in RAM (tmpfs)
  1. starts the image with `Backtier:SslMode` `VerifyFull` and the test CA as `Backtier:RootCertificate`
  1. seeds the database with the `Data` folder of the integration test repository
  1. checks the API log for `is encrypted using TLS`, and that it contains neither `NOT encrypted` nor `not fully verified`
  1. checks that a wrong CA and `Backtier:SslMode` `Disable` stop the API with exit code 1 and the expected message

Every step prints `OK:` or `FAIL:`. The script ends with `All TLS checks passed` and leaves the API running on `http://localhost:5000` with the seeded data. Follow the API log with `docker logs -f comet-api`.

**If the script reports `FAIL:` FIX FIRST before you continue.**

### 3. Run the integration tests against the container

In a second terminal, while the container from step 2 is running:

```bash
cd ecss-10-25-annexc-integration-tests/IntegrationTestSuite
dotnet test MessagePackIntegrationTests/MessagePackIntegrationTests.csproj --settings .runsettings
dotnet test WebservicesIntegrationTests/WebservicesIntegrationTests.csproj --settings .runsettings
```

**Both test projects must pass. If a test fails FIX FIRST before you continue.**

### 4. Clean up

```bash
docker rm -f comet-api comet-db && docker volume rm comet-db-tls
```

`docker-verify-tls.sh` also removes the containers of a previous run when it starts. Because the database is in RAM, every run starts with a freshly seeded database.

Only after these steps pass, build and push the attested image with `./docker-build-attested.sh x.y.z`, as described on the [[Dockerize]] page.
