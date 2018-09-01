[work in progress]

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

In this shell, run the following command to create the default **aroundthetable-dev** database:

```
use aroundthetable-dev
```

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

Point your browser to `http://localhost:8080` and you should see our welcome page.

## Run tests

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

```
docker run -it -p 8080:8080 -v `pwd`:/root/around-the-table -w /root/around-the-table swift:4.1 bash
```

```
export ATT__DATABASE__URI=mongodb://host.docker.internal:27017
```

```
export ATT__DATABASE__NAME=aroundthetable-test
```

note fewer tests

`swift package update`


TODO: Add links to Configuration, Deploying to IBM Cloud, Architecture and patterns