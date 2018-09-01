This page explains how to run the project and its test suite.

## Prerequisites

Make sure you have the following software installed. 

### Swift 4.1

On macOS, Swift 4.1 comes bundled with Xcode 9.4. On Linux, get it from [swift.org](https://swift.org).

Run `swift --version` to verify you have version 4.1.x. A newer version may not work.

### MongoDB 3.2

On macOS, install MongoDB via [Homebrew](https://brew.sh). On Linux, use your native package manager.

A newer version should be fine for development. Just don't use any features that have been added in recent versions, as we use version 3.2 in production.

### Database

Make sure MongoDB is running, then run `mongo` to connect to the database and open a shell. In this shell, run the following commands:

```
use aroundthetable-dev
db.activities.createIndex({"location.coordinates": "2dsphere"})
exit
```

This sets up a required index on the `activities` collection.

You now have an empty database ready to go.

## Run

Other than the required database index, the project doesn't require any configuration and should run out of the box.

First, clone the project:

```
git clone https://github.com/svanimpe/around-the-table.git
```

Then run it:

```
cd around-the-table
swift run
```

This will download and build the project's dependencies, build the project and run it.

You should see the following message when the server starts:

```
Starting Kitura on port 8080...
```

Point your browser to `http://localhost:8080` and you should see our welcome page.

## Run tests

Before you can run the test suite, you first need to import our **aroundthetable-test** database. This database provides a fixed environment for the tests to run in.

Run the following command from the project's root directory to import the database:

```
mongorestore Tests/AroundTheTableTests/Fixtures/dump
```

You also need to overwrite the default database name and point to the test database:

```
export ATT__DATABASE__NAME=aroundthetable-test
```

You can now run the test suite:

```
swift test
```

While you shouldn't see any test failures, occasional failures are to be expected as some of the tests involve network communication. Run the tests several times before jumping to conclusions.

Remember to  the environment variable that overwrites the database name before you run the project again:

```
unset ATT__DATABASE__NAME
```

-> Configuration
-> Cloud Object Storage

## Creating an Xcode project

