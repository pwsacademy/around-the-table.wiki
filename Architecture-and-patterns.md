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

Here's an overview of the project's architecture:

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

## Persistence

- Extend models for BSON Primitive, also BSONExtensions
- Layer (except for ObjectId)
- SQL vs NoSQL
- Extension oriented

## Routing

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