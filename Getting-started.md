This page explains how to run the project and its test suite.

## Prerequisites

Make sure you have the following software installed:

### Swift 4.1

On macOS, Swift 4.1 comes bundled with Xcode 9.4. On Linux, get it from [swift.org](https://swift.org).

Run `swift --version` to verify you have version 4.1.x. A newer version may not work.

### MongoDB 3.2

On macOS, install MongoDB via [Homebrew](https://brew.sh). On Linux, use your native package manager.

A newer version should be fine for development. Just don't use any features that have been added in recent versions, as we use version 3.2 in production.

## Database

Before you can run the project, you need to set up the database.

Start MongoDB, then run `mongo` to open a shell.

In this shell, run the following command:

```
use aroundthetable-dev
```

**aroundthetable-dev** is the default database name.

Next, create a required index on the **activities** collection:

```
db.activities.createIndex({"location.coordinates": "2dsphere"})
```

You now have an empty database ready to go. Run `exit` to exit the shell.

## Run

With the database in place, you're now ready to run the project. 

First, clone the project:

```
git clone https://github.com/svanimpe/around-the-table.git
```

Then run it:

```
cd around-the-table
swift run
```

This will download and build the project's dependencies, build the project, and run it.

You should see the following message when the server starts:

```
Starting Kitura on port 8080...
```

Point your browser to **http://localhost:8080** and you should see a welcome page.

## Test

Before you can run the test suite, you need to import the **aroundthetable-test** database. This database provides a fixed environment for the tests to run in.

Run the following command from the project's root directory to import the database:

```
mongorestore Tests/AroundTheTableTests/Fixtures/dump
```

Next, overwrite the default database name by setting the following environment variable:

```
export ATT__DATABASE__NAME=aroundthetable-test
```

This tells the project to use the **aroundthetable-test** database instead of the default **aroundthetable-dev**.

You can now run the test suite: 

```
swift test
```

While you shouldn't see any test failures, occasional failures are to be expected as some of the tests involve network communication. Run the tests several times before jumping to conclusions.

Remember to unset the environment variable that overwrites the database name before you run the project again:

```
unset ATT__DATABASE__NAME
```

## Test with Docker

If you're developing on macOS, it's good practice to also test your project on Linux, as you will likely run it on a Linux server in production.

Swift has an official Docker image that makes this very easy. Simply install Docker and run the following command from the project's root directory.

```
docker run -it -p 8080:8080 -v `pwd`:/root/around-the-table -w /root/around-the-table swift:4.1 bash
```

This does several things:
- It creates an Ubuntu 16.04 environment with Swift 4.1 installed.
- It maps the current directory to **/root/around-the-table**.
- It maps port 8080 so you can connect to your project.
- It opens a Bash shell and drops you in the **/root/around-the-table** directory.

In the Docker shell, set the following environment variable to configure the database connection:

```
export ATT__DATABASE__URI=mongodb://host.docker.internal:27017
```

You can now build and run the project with `swift run`. Thanks to the mapped port, you should be able to connect to it through **http://localhost:8080**.

> If the project fails to compile, run `swift package update` first. Some dependencies differ between macOS and Linux, and you may have to reset them every time you switch between the two.
>
> If `swift package update` didn't resolve the issue, remove the **.build** directory so the project has to be built from scratch.

To run the tests, remember to configure the database name:

```
export ATT__DATABASE__NAME=aroundthetable-test
```

Then run `swift test`.

All tests should pass on Linux, but you may see fewer tests. Foundation isn't fully supported on Linux yet. Some non-critical tests are commented out if they don't work properly on Linux.

## Where to go next

To learn more about how to configure the project, see [Configuration](https://github.com/pwsacademy/around-the-table/wiki/Configuration).

If you'd like to deploy the project to IBM Cloud, see [Deploying to IBM Cloud](https://github.com/pwsacademy/around-the-table/wiki/Deploying-to-IBM-Cloud).

To learn more about how the project works, see [Architecture and patterns](https://github.com/pwsacademy/around-the-table/wiki/Architecture-and-patterns).