# Introduction

The CDP4-COMET Webservices and database are available as Docker images. This page describes how a Docker image is released, what is done for a .NET security release, and how to build an image locally. To deploy these images refer to the [[Docker]] page. For complete documentation on Docker itself, please refer to the [official docs](https://docs.docker.com/)

> These docs are written for developers that have access to the Starion Group account on Docker Hub. However, if you don't have such an account you can still use these steps to build, tag and push to your own private docker repository.

This image can be pushed to a [private repository](https://www.sonatype.com/nexus-repository-oss) or a public one such as [Docker Hub](https://hub.docker.com/r/stariongroup/).

# Releasing a new Docker image

A release is made from `development`. Its version follows [SEMVER](https://semver.org/) and is set in `Directory.Build.props` (`<Version>`). During a release-candidate phase the next version is the next release candidate (for example `11.0.0-RC5`).

The image is built and published by the [Release Docker Image](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/actions/workflows/release-image.yml) workflow (`.github/workflows/release-image.yml`) when a version tag is pushed. **Pushing the tag publishes the image**, so everything that has to be verified is verified before the tag is pushed.

  1. Prior to making a new release verify that all unit tests in the solution pass and that all the integration tests pass. **If the tests fail FIX FIRST before you continue**
  1. Update `<Version>` in `Directory.Build.props` and push to GitHub
  1. Verify that the integration test suite executed by the GitHub action passes. **If the tests fail FIX FIRST before you continue**
  1. Build the image locally with `./docker-build-local.sh x.y.z` and verify it with `./docker-verify-tls.sh`, including the TLS connection to PostgreSQL and the integration test suite, as described in [Verify the local Docker container](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/wiki/Build#verify-the-local-docker-container). The release workflow does not verify the TLS connection. **If any check or test fails FIX FIRST before you continue**
  1. Create the tag `x.y.z` on the commit to release and push it. The tag is the `<Version>` of `Directory.Build.props`, without a prefix (for example `11.0.0` or `11.0.0-RC5`):
     ```
     git tag x.y.z
     git push origin x.y.z
     ```
  1. Wait for the [Release Docker Image](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/actions/workflows/release-image.yml) run of the tag to succeed (see [What the release workflow does](#what-the-release-workflow-does)). Its summary lists the published tags, the digest of the image and the runtime image.
  1. Create the release on GitHub from the tag, with the [release notes template](#release-notes-template) below. **The release notes state the .NET runtime version and the base image tag**, so that operators can tell whether their image is affected by a .NET security advisory.
  1. Update the description on the Docker Hub page

## What the release workflow does

  1. It checks that the tag is the `<Version>` of `Directory.Build.props`, and fails when it is not.
  1. It builds an image from the tag and runs the integration test suite against it. **Nothing is published when a test fails.**
  1. It builds the image once, with the SBOM and the provenance of BuildKit, and pushes it to [Docker Hub](https://hub.docker.com/r/stariongroup/comet-webservices-community-edition) (`stariongroup/comet-webservices-community-edition`) and to the GitHub Container Registry (`ghcr.io/stariongroup/comet-webservices-community-edition`). Both registries hold the same image, with the same digest. The build image is the latest `mcr.microsoft.com/dotnet/sdk:10.0`; the runtime image is the exact version in the `FROM` line of the `Dockerfile` (for example `mcr.microsoft.com/dotnet/aspnet:10.0.16-alpine3.25`).
  1. The image is tagged with the version. The tag `latest` is only moved by a release without a pre-release suffix: a release candidate does not become `latest`.
  1. It creates a signed build provenance attestation for the image and pushes it to both registries. It proves which workflow run, repository and commit the image comes from:
     ```
     gh attestation verify oci://ghcr.io/stariongroup/comet-webservices-community-edition:x.y.z --owner STARIONGROUP
     ```

The workflow does not create the GitHub release and does not update the description on Docker Hub.

When a run fails for a reason that is not in the commit (for example a registry that is unavailable), start the workflow again by hand for the existing tag, with `publish` ticked:

```
gh workflow run release-image.yml -f tag=x.y.z -f publish=true
```

Without `publish` the image is built and tested, but not pushed. When the commit itself has to change, release a new version: do not move a tag that has been pushed.

## Building and pushing by hand

`./docker-build-attested.sh x.y.z` builds the image with the SBOM and provenance attestations and pushes it to Docker Hub with the `latest` and version tags. Use it for your own repository, or when the release workflow cannot be used. It does not run the integration tests, does not push to the GitHub Container Registry, does not create the signed attestation, and it moves `latest` for a release candidate as well. To build an image locally without pushing it, use `./docker-build-local.sh x.y.z`.

# Release notes template

Every release uses this template:

```markdown
The official CDP4-COMET Web Services releases are published on [Docker hub](https://hub.docker.com/r/stariongroup/comet-webservices-community-edition) and on the GitHub Container Registry (`ghcr.io/stariongroup/comet-webservices-community-edition`).

**.NET runtime:** 10.0.16 ([release notes](https://github.com/dotnet/core/blob/main/release-notes/10.0/10.0.16/10.0.16.md)), base image `mcr.microsoft.com/dotnet/aspnet:10.0.16-alpine3.25`
**.NET security release:** yes

The following has been implemented in this release:
- [Fix] ...; fixes #...
- [Update] dotnet/aspnet base image to 10.0.16-alpine3.25 (.NET security release)
```

Where the values come from:

  - **Base image:** the runtime image in the `FROM` line of the `Dockerfile` of the tagged commit.
  - **.NET runtime:** the version at the start of the base image tag (`10.0.16` in `10.0.16-alpine3.25`). The running server logs the same version at startup:
    ```
    INF Runtime: .NET 10.0.16 on Alpine Linux v3.25 (linux-musl-x64)
    ```
  - **.NET security release:** `yes` when the base image was updated since the previous release to a .NET release that fixes a vulnerability. The base image pull request states it (`Security release: true`); otherwise look it up in the [.NET 10 release notes](https://github.com/dotnet/core/tree/main/release-notes/10.0). `no` when the base image did not change, or changed to a release without security fixes.

# .NET security releases

Microsoft publishes .NET servicing releases on the second Tuesday of the month ("Patch Tuesday"), most of them with security fixes. The Docker image contains the .NET runtime, so **operators cannot apply these fixes themselves: they need a new CDP4-COMET image.**

## What happens automatically

  1. Every Wednesday, the [Docker Base Image Update](https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/actions/workflows/docker-base-image-update.yml) workflow (`.github/workflows/docker-base-image-update.yml`) checks whether Microsoft has published a newer `mcr.microsoft.com/dotnet/aspnet` tag for the .NET version in the `Dockerfile`: the newest patch, on the newest Alpine release. It can also be started by hand (`gh workflow run docker-base-image-update.yml`).
  1. When there is one, it opens a pull request to `development` titled `[Bump]: Bump dotnet/aspnet from <old> to <new>`, on the branch `docker-base-image/aspnet-<new>`. The description states the .NET runtime version, a link to its release notes, and **`Security release: true`, `false` or `unknown`**. `unknown` means that Microsoft had not yet published the release metadata when the workflow ran: look it up in the release notes.
  1. It builds an image from that branch, runs the integration test suite against it, and reports the result as the `Docker image integration tests` status and in a comment on the pull request.
  1. A tag that has been proposed before, in an open or a closed pull request, is not proposed again.
  1. Dependabot (`.github/dependabot.yml`) opens pull requests for the NuGet packages, with the .NET packages (`Microsoft.*` and `System.*`) grouped into one pull request, and for the GitHub Actions that the workflows use. It does not update the Docker base image.

## What stays manual

  1. Review and merge the base image pull request once its checks pass, including `Docker image integration tests`. Merge the .NET NuGet pull request of the same servicing release as well.
  1. **When the base image pull request says `Security release: true`** (a vulnerability fixed in ASP.NET Core, Kestrel or the runtime), **release a new version, even when nothing else changed**: pushing its tag publishes the image. Follow [Releasing a new Docker image](#releasing-a-new-docker-image), with the next version of `development`: the next patch, minor or major version according to SEMVER for everything merged since the previous release, or the next release candidate during a release-candidate phase. The release therefore ships everything else that is merged on `development` as well, so `development` must be releasable. In the release notes, set **.NET security release** to `yes`.
  1. When it says `false`, the updated base image goes out with the next regular release.
  1. Check `dotnet list COMET-WebServices.sln package --vulnerable --include-transitive` before the release. The `nuget package reference check` workflow runs the same check every day. GitHub disables scheduled workflows, including the base image update, after 60 days without activity in the repository, so check that they are still enabled (`gh workflow list --all`).

The .NET releases are listed on the [.NET 10 release notes](https://github.com/dotnet/core/tree/main/release-notes/10.0) page.
