# Integration Test Suite

The CDP4-COMET WebServices are verified with an integration test suite that sends HTTP requests to a running server and checks the responses. The test suite lives in its own repository, [[ecss-10-25-annexc-integration-tests|https://github.com/STARIONGROUP/ecss-10-25-annexc-integration-tests]], so that it can be run against any ECSS-E-TM-10-25 Annex C.2 implementation, not only against the CDP4-COMET WebServices.

The unit tests in the solution of the WebServices test classes in isolation. The integration test suite tests the server as a whole: the REST API, the business logic, the [[side effects|CometServer-SideEffects]] and the PostgreSQL database together.

## What the test suite contains

The solution `IntegrationTestSuite/WebservicesIntegrationTests.sln` has two test projects, both NUnit projects for .NET 10:

| Project | Tests |
| ------- | ----- |
| `WebservicesIntegrationTests` | the REST API with JSON: GET and POST requests for every class of the data model, [[long running tasks|ICD#long-running-tasks]], the [[export|ICD#export]] and the CDP4-COMET extensions |
| `MessagePackIntegrationTests` | that the server returns the same content as [[MessagePack|ICD#messagepack]] as it does as JSON |

The tests of `WebservicesIntegrationTests` are found in `Tests/`, in a folder per class of the data model: `Tests/SiteDirectory/<ClassName>` and `Tests/EngineeringModel/<ClassName>`. A test fixture usually has JSON files next to it, with the bodies of the POST requests it sends.

The tests are marked with NUnit categories, so that a part of the suite can be run:

| Category | Tests |
| -------- | ----- |
| `GET` | GET requests |
| `POST` | POST requests |
| `EXPORT` | the `/export` route |
| `LargeModel` | seeding a large engineering model and creating a new model from it |
| `CdpVersion_1_1_0` | the CDP4-COMET extensions. These tests send the `Accept-CDP` header. Leave them out to test an implementation of plain ECSS-E-TM-10-25 |

For example, to run the tests without the CDP4-COMET extensions:

```
dotnet test IntegrationTestSuite/WebservicesIntegrationTests/WebservicesIntegrationTests.csproj --filter "TestCategory!=CdpVersion_1_1_0"
```

## The test data: seed and restore

All tests run against one known data set: the Annex C.3 exchange file in the `Data/` folder of the test repository. The tests use the `iid`s and revision numbers of that data set, so the data set is the contract of the test suite: never change `Data/` to make a test pass.

The test suite uses two routes of the WebServices, see [[Seed and Restore|ICD#seed-and-restore]]:

  - `POST /Data/Exchange` seeds the server: it replaces all data by the content of the zip file. This is done once, before the tests run.
  - `GET /Data/Restore` puts the data back in the state it had right after the seed. A test fixture that changes data derives from `WebClientTestFixtureBaseWithDatabaseRestore`, which restores the data before its first test and after every test.

Both routes are switched off by default. The WebServices must be started with these [[Configuration]] settings:

```
Backtier__IsDbSeedEnabled=true
Backtier__IsDbRestoreEnabled=true
```

> **Never enable these settings on a production server.** Anyone who can reach these routes can replace or reset all data.

Because every test shares the same data, the tests run one after the other: `.runsettings` sets one test worker, and the fixtures are `[SingleThreaded]`. Do not run the test suite twice at the same time against the same server.

## Running the test suite locally

You need:

  - Docker
  - the .NET 10 SDK
  - `bash`, `zip` and `curl`. On Windows, use Git Bash or WSL to run the scripts.
  - clones of [[COMET-WebServices-Community-Edition|https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition]] and [[ecss-10-25-annexc-integration-tests|https://github.com/STARIONGROUP/ecss-10-25-annexc-integration-tests]]

### 1. Start the test database

The `stariongroup/cdp4-test-database-community-edition` image contains a PostgreSQL server that is prepared for the test suite. The command below keeps the data in memory (`--tmpfs`) and switches off the safety settings of PostgreSQL that make writing slow. This makes the restore after every test fast, but the data is **lost** when the container stops.

```
docker run -p 5432:5432 \
  --tmpfs /var/lib/postgresql/18/docker:rw,size=1g,mode=700 \
  -d \
  --name cdp4-test-database-community-edition \
  -e POSTGRES_PASSWORD=cdp4-comet \
  stariongroup/cdp4-test-database-community-edition:5.0.0 \
  -c fsync=off \
  -c synchronous_commit=off \
  -c full_page_writes=off \
  -c shared_buffers=512MB \
  -c max_locks_per_transaction=2048 \
  -c statement_timeout=3000
```

> Never use these settings for a database that holds real data.

### 2. Start the WebServices

From the root of the WebServices repository:

```
./run-comet.sh
```

The script builds the solution in Release and starts the server on `http://localhost:5000`, connected to the database on `localhost:5432`, with seed and restore enabled. The server can also be started from an IDE to debug it, but the test suite then runs much slower.

### 3. Run the test suite

From the root of the test repository:

```
./run-integration-tests.sh
```

The script:

  1. zips the content of `Data/` and seeds the server with it through `/Data/Exchange`. It stops when the seed fails.
  2. restores and builds the test solution
  3. runs `MessagePackIntegrationTests`, then `WebservicesIntegrationTests`
  4. prints PASS or FAIL per project
  5. lists the names of the tests that failed

The exit code is 0 only when all tests passed. The output of every run is kept in `logs/<timestamp>/`; `logs/latest` points to the last run. A failed test can then be run on its own with `dotnet test --filter`.

The script seeds the server at `WEBSERVICE_URL` (default `http://localhost:5000`). The tests themselves read the address of the server, the user name and the password from `settings.json` (`WebservicesIntegrationTests`) and `appsettings.json` (`MessagePackIntegrationTests`). To test a server at another address, set `WEBSERVICE_URL` **and** change both files, but do not commit that change:

```
{
  "Username": "admin",
  "Password": "pass",
  "Hostname": "http://localhost:5000"
}
```

## The test suite in the continuous integration

The `CodeQuality.yml` workflow of the WebServices runs the test suite on every push to `development` and `master` and on every pull request, see [[CodeQuality.yml|https://github.com/STARIONGROUP/COMET-WebServices-Community-Edition/blob/development/.github/workflows/CodeQuality.yml]]. It:

  1. builds the WebServices and runs the unit tests
  2. starts the test database, which only accepts connections over TLS, see [[TLS to PostgreSQL|TLS-PostgreSQL]]
  3. starts the WebServices under `dotnet-coverage`, so that the code that the integration tests run counts for the code coverage
  4. checks out the `development` branch of the test repository, zips `Data/` and seeds the server
  5. runs `MessagePackIntegrationTests` and `WebservicesIntegrationTests`, with `.runsettings`
  6. merges the code coverage of the unit tests and the integration tests and sends it to SonarCloud

A change to the WebServices that changes the behaviour of the REST API needs a change to the test suite as well. The workflow uses the `development` branch of the test repository, so merge the change to the test suite there first. Until then the tests that expect the old behaviour fail.

## Writing a test

  - Add the test to the fixture of the class it tests, in `Tests/SiteDirectory` or `Tests/EngineeringModel`. Put the body of a POST request in a JSON file next to the fixture.
  - Derive a fixture that changes data from `WebClientTestFixtureBaseWithDatabaseRestore`, so the next test starts from the seeded data again.
  - Mark the test with the category `GET` or `POST`. Mark a test of a CDP4-COMET extension with `[CdpVersion_1_1_0]` as well.
  - Use the `iid`s from `Data/`. When a test needs data that is not in the data set yet, add it to `Data/` and check that all other tests still pass.
  - A test of a [[side effect|CometServer-SideEffects]] sends a POST request that makes the rule apply, and checks the things that the server returns.

More about the test suite can be found in the [[README|https://github.com/STARIONGROUP/ecss-10-25-annexc-integration-tests#readme]] and the [[wiki|https://github.com/STARIONGROUP/ecss-10-25-annexc-integration-tests/wiki]] of the test repository.
