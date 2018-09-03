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

The dashed arrow shows an optional dependency on Cloud Object Storage. If Cloud Object Storage is enabled, it is used to cache images and avoid deep linking to BoardGameGeek or Facebook.

## Models

The following types are used throughout the application:

[**User**](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Models/User.swift)

A user can host and join activities and has one or more authentication credentials.

[**Game**](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Models/Game.swift)

A tabletop game. This data is gathered from BoardGameGeek's XML API.

[**Activity**](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Models/Activity.swift)

A gaming activity created by a host who sets the date, time, and headlining game. Other users can request to join this activity by submitting a registration.

[**Conversation**](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Models/Conversation.swift)

A conversation between a host and a player. Notifications regarding the activity and its registrations show up as messages in the conversation.

[**Location**](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Models/Location.swift)

The location of a user or activity.

[**Coordinates**](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Models/Coordinates.swift)

A pair of coordinates describing a geographic point. These are used as part of locations and to calculate distances.

[**Sponsor**](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Models/Sponsor.swift)

Sponsors aren't users and are stored separately. A sponsor has a weight that determines how often the sponsor is shown.

## Persistence

### Layers

Persistence is implemented as a layer. While the routing layer isn't completely agnostic of how the persistence layer is implemented, it only interfaces with the persistence layer and never the database directly.

There is a one-way dependency between the routing layer and the persistence layer. The routing layer depends on the persistence layer, but the latter is agnostic of how it is used.

### Extensions

The persistence layer is represented by a single [`Persistence`](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Persistence/Persistence.swift) object. Instead of creating separate repository types, repositories are implemented as extensions on the [`Persistence`](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Persistence/Persistence.swift)  type.

```swift
/*
 * UserRepository.swift
 */
extension Persistence {

  func add(_ user: User) { /* ... */ }
  func user(withID id: ObjectId) { /* ... */ }
  func update(_ user: User) { /* ... */ }
}
```

This technique has several benefits:

- There is only one object that holds state and has access to the database.
- There is only one object to inject into users of the persistence layer.
- A single object improves discoverability. All persistence operations are methods on this object. The grouping of methods into repositories is somewhat arbitrary.

### BSON conversion

Model types include extensions to conform them to the `BSON.Primitive` protocol. This makes it possible to use models in BSON documents.

These extensions also include a failable initializer to initialize a model from a BSON primitive. These initializers are similar to the ones provided by MongoKitten.

Finally, [**BSONExtensions.swift**](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Models/BSONExtensions.swift) adds `BSON.Primitive` conformance to Swift types, such as ranges and URLs, so they can also be used in BSON documents.

### SQL vs. NoSQL

The primary reason this project uses MongoDB is that, at the time the project started, it had by far the best driver support, thanks to [MongoKitten](https://github.com/OpenKitten/MongoKitten).

While this choice has provided some benefits, it also has its drawbacks. We'd love to see a fork of this project reimplement the persistence layer on top of a properly normalized SQL database. This would let us compare both implementations and re-evaluate our decision.

## Routes

### Extensions

The routing layer, like the persistence layer, consists of a single object with various extensions.

The [`Routes`](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Routes/Routes.swift) object holds state, such as a [`Persistence`](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Persistence/Persistence.swift)  object to access the persistence layer, and configures a Kitura `Router` with the application's routes.

```swift
/*
 * Routes.swift
 */
class Routes {

  let persistence: Persistence

  func configure(using router: Router) {
    /* ... */
  }
}
```

### Hierarchy

Routes form a hierarchy. The configuration method defined in [**Routes.swift**](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Routes/Routes.swift) delegates to configuration methods defined in extensions, each of which is passed a subrouter to configure and can in turn create more subrouters.

```swift
/*
 * Routes.swift
 */
class Routes {

  func configure(using router: Router) {
    /* ... */
    configureWebRoutes(using: router.route("web"))
  }
}

/*
 * WebRoutes.swift
 */
class Routes {

  func configureWebRoutes(using router: Router) {
    /* ... */
    configureWebUserRoutes(using: router.route("user"))
  }
}

/*
 * WebUserRoutes.swift
 */
class Routes {

  func configureWebUserRoutes(using router: Router) {
    /* ... */
  }
}
```

## Input and output

The routing layer uses the following components to handle input from and output to the user.

### Forms

When the user submits a form through a POST request, this form is parsed using a `Codable` form type. This provides a type-safe way to parse form data.

Form types adhere to the following conventions:

- A property's name matches the corresponding `<input>` tag's `name` attribute.
- Optional form fields are modelled using optionals, not sentinel values.
- When multiple form fields (such as date components) represent a compound value (such as a date), a computed property is added to return the compound value. This property may return `nil` if one of the form fields is invalid.
- If a form requires validation, a computed property `isValid` is added to perform this validation.

Route handlers use the following pattern to parse a form:

```swift
guard let form = try? request.read(as: SomeForm.self), form.isValid else {
  response.status(.badRequest)
  return next()
}
```

This returns a **400 Bad Request** response when a form fails to parse or is invalid.

### View models

View models are `Codable` types that provide a rendering context. They provide a type-safe way of building a rendering context. Kitura converts view models to dictionaries when rendering a response:

```swift
try response.render("template", with: someViewModel)
```

View models are single-use types and are never shared. Every template has its own view model and model types aren't used as view models (except for trivial types). While this does result in many similar types, it greatly improves local reasoning, making the application much easier to understand and maintain.

[**CodableExtensions.swift**](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Models/CodableExtensions.swift) adds `Codable` conformance to Swift types that are commonly used in view models, such as ranges.

### Views

Stencil templates are used to render HTML. Inheritance (`{% extends %}`) and composition (`{% include %}`) are used to structure templates:

- All templates inherit from the parent template [**base.stencil**](https://github.com/svanimpe/around-the-table/blob/master/Views/nl_BE/base.stencil) which provides the main structure of a page.
- Common snippets have their own files and are included where needed. Snippets can include JavaScript and can be parameterized, effectively creating reusable component, such as an [address picker](https://github.com/svanimpe/around-the-table/blob/master/Views/nl_BE/snippets/address-picker.stencil).

A single endpoint may have multiple templates. The activity page, for example, has different templates for when the user is a player or a host. While this does result in some duplicate code, it greatly reduces the complexity of the templates.