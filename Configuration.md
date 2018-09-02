[work in progress]

This page explains how the project is configured and lists the available settings.

## Sources

Settings are loaded from two sources:

- [**settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json) contains default settings suitable for a development environment.
- Environment variables provide private settings, such as API tokens, and can overwrite default settings.

Settings follow these naming conventions:

- Names are written in all caps.
- Underscores are used as word separators.
- Double underscores are used as separators for nested settings.
- All settings are prefixed with **ATT** to avoid conflicts with other environment variables.

The [`Settings`](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Settings.swift) type provides type-safe access to these settings. It uses the [Configuration](https://github.com/IBM-Swift/Configuration) package to load and merge settings from both sources.

## Basic settings

**ATT__CUSTOM_DOMAIN**

If you've configured a custom domain name for your production instance, set it here. The [forwarding middleware](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Middleware/ForwardingMiddleware.swift) will then forward all requests to this custom domain name.

The value of this setting must not include a protocol, as this is handled elsewhere. An example value is `www.rond-de-tafel.be`.

This setting is optional and should only be set in production environments.

**ATT__DEFAULT_GAME_PICTURE**

A placeholder image for games that lack a cover image. This should be about 500x500px in size.

The value of this setting must be an absolute or relative URL, suitable for use in an `img` tag.

A default value is provided by [**settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json)

**ATT__DEFAULT_GAME_THUMBNAIL**

A thumbnail version of the previous image. This should be about 200x200px in size.

The value of this setting must be an absolute or relative URL, suitable for use in an `img` tag.

A default value is provided by [**settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json)

**ATT__DEFAULT_PROFILE_PICTURE**

The default profile picture for a user. This should be about 200x200px in size.

The value of this setting must be an absolute or relative URL, suitable for use in an `img` tag.

A default value is provided by [**settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json)

**ATT__GOOGLE__SECRET**

An API key for Google Maps and Places.

A default value is provided by [**settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json). However, this key is unrestricted and should only be used for development. In a production environment, you should overwrite this key with your own, restricted key.

**ATT__SESSION_SECRET**

A secret used to encrypt the session cookie.

A default value is provided by [**settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json). In a production environment, you should overwrite this. Any random string will do.

## Database

**ATT__DATABASE__URI**

Configures the database connection. This URI should include all required parameters except for the database name.

A default value is provided by [**settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json).

**ATT__DATABASE__NAME**

The database name. 

A default value is provided by [**settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json).

**ATT__DATABASE__SERVICE**

On IBM Cloud, the database is connected as a service and this setting should contain the service name.

This setting is optional and should only be set in a cloud environment. If set, the database connection is loaded from the service instead of **ATT__DATABASE__URI**.

## Localization

**ATT__DEFAULT_COORDINATES__LATITUDE**\
**ATT__DEFAULT_COORDINATES__LONGITUDE**

The default location on which empty maps are centered. Set this to a central location in your area.

A default value is provided by [**settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json).

**ATT__GOOGLE__COUNTRIES**

An array of country codes. When the user has to enter an address, the Google Places autocompletion results will be limited to these countries.

A default value is provided by [**settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json).

**ATT__LOCALE**

The locale identifier for your area. This is used to localize anything that needs localization, such as views, strings and dates. The list of valid identifiers is available via the `Locale.availableIdentifiers` property.

A default value is provided by [**settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json).

To add support for a new locale, you need to localize the following files:

- **Views/locale** contains the Stencil templates used to render the web front-end.
- **strings-locale.json** contains all localized strings. The [`Strings`](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Strings.swift) type provides type-safe access to these strings.

**ATT__TIME_ZONE**

The time zone for your area. This is used to display dates.

A default value is provided by [**settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json).

## Facebook Web Login

**ATT__FACEBOOK__APP**

A default value is provided by [**settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json).

**ATT__FACEBOOK__SECRET**

A default value is provided by [**settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json).

## Cloud Object Storage

**ATT__COS__API_KEY**
**ATT__COS__BUCKET_URL**