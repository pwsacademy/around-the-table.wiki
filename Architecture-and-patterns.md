[work in progress]

This page gives an overview of Around The Table's architecture and some of the patterns used in its implementation.

## Modules

The project is split into three modules:

- **Main** contains an executable that configures and starts a Kitura server.
- **AroundTheTable** is a library that contains most of the project's implementation.
- **AroundTheTableTests** is a test suite for **AroundTheTable**. It contains mostly unit tests but some end-to-end tests as well.

Splitting **Main** from **AroundTheTable** is required for testing as Swift Package Manager doesn't support testing executable targets.

## Architecture overview

Around The Table is a server-side web application. It processes GET and POST requests and returns HTML.

Here's an overview of the application's architecture:

<p align="center">
    <img src="https://github.com/svanimpe/around-the-table/blob/master/Documentation/Wiki/architecture.png" alt="Architecture diagram">
</p>

The numbered arrows show how a request is processed:

1. The client sends a GET or POST request. This request is routed to the appropriate route handler.
2. If the request contains a form (as is usually the case for a POST request), that form is decoded and validated.
3. The route handler calls into the persistence layer to get or store data.
4. The persistence layer queries the database and/or BoardGameGeek XML API.
5. The persistence layer transforms the data it received into model types and returns these to the route handler.
6. The route handler builds a view model for the template it's about to render.
7. The route handler renders a template, using the view model as a rendering context.
8. The resulting HTML is returned to the client.

The dotted arrow shows an optional dependency on Cloud Object Storage. If Cloud Object Storage is enabled, the routing layer will use it to cache images and avoid deep linking into BoardGameGeek or Facebook.

## Models

The following types are used throughout the application:

**User**

A user has one or more authentication credentials and can host and join activities.

**Game**

A tabletop game. Most of this data is gathered from BoardGameGeek's XML API.

**Activity**

A gaming activity is created by a host who sets the date and time, and a headlining game. Users can then request to join this activity by submitting a registration.

**Conversation**

A conversation between two users regarding an activity. Notifications regarding an activity and its registrations show up as messages in a conversation.

**Location**

The location of a user or activity.

**Coordinates**

A pair of coordinates describing a geographic point. These are used as part of locations and to calculate distances.

**Sponsor**

Sponsors aren't users and are stored separately. A sponsor has a weight that determines how often the sponsor is shown.

## Persistence

### Layer

Persistence is implemented as a proper layer. While the routing layer isn't completely agnostic of how the persistence layer is implemented, it only interfaces with the persistence layer and never the database directly.

There is a one-way dependency between the routing layer and the persistence layer. The routing layer depends on the persistence layer, but the latter is agnostic of how it is used.

### Extension-oriented

### Conversion
- Extend models for BSON Primitive, also BSONExtensions

### SQL vs. NoSQL

The primary reason this project uses MongoDB is that, at the time the project started, it had by far the best driver support, thanks to [MongoKitten](https://github.com/OpenKitten/MongoKitten).

While this choice has provided some benefits, it also has it drawbacks. We'd love to see a fork of this project reimplement the persistence layer on top of a properly normalized SQL database. This would allow us to compare both implementations and re-evaluate our decision.

## Routes

- Extension oriented
- Subrouters (router.route("prefix"))

## Forms

- Don't reuse types

## View models

- Don't reuse types, local reasoning!

## Views

- Separate templates per use case, not per page, to simplify control flow
- Use template inheritance (extends) and composition (include)
- CodableExtensions