This page explains how the project is configured and lists the available settings.

## Sources

Settings are loaded from two sources:

- [**settings.json**](https://github.com/pwsacademy/around-the-table/blob/master/Configuration/settings.json) contains default settings suitable for a development environment.
- Environment variables provide private settings, such as API tokens, and overwrite default settings.

Settings follow these naming conventions:

- Names are written in all caps.
- Underscores are used as word separators.
- Double underscores are used as separators for nested settings.
- The prefix **ATT** is used to avoid conflicts with other environment variables.

The [`Settings`](https://github.com/pwsacademy/around-the-table/blob/master/Sources/AroundTheTable/Settings.swift) type provides type-safe access to settings. It uses the [Configuration](https://github.com/IBM-Swift/Configuration) package to load and merge settings from both sources.

## Basic settings

**ATT__CUSTOM_DOMAIN**

If you've configured a custom domain name for your production instance, set it here. The [forwarding middleware](https://github.com/pwsacademy/around-the-table/blob/master/Sources/AroundTheTable/Middleware/ForwardingMiddleware.swift) will then forward all requests to this custom domain name.

The value of this setting must not include a protocol, as this is handled elsewhere. An example value is `www.rond-de-tafel.be`.

This setting is optional and should only be set in production environments.

**ATT__DEFAULT_GAME_PICTURE**

A placeholder image for games that lack a cover image. This should be about 500x500px in size.

The value of this setting must be an absolute or relative URL, suitable for use in an `img` tag.

A default value is provided by [**settings.json**](https://github.com/pwsacademy/around-the-table/blob/master/Configuration/settings.json)

**ATT__DEFAULT_GAME_THUMBNAIL**

A thumbnail version of the previous image. This should be about 200x200px in size.

The value of this setting must be an absolute or relative URL, suitable for use in an `img` tag.

A default value is provided by [**settings.json**](https://github.com/pwsacademy/around-the-table/blob/master/Configuration/settings.json)

**ATT__DEFAULT_PROFILE_PICTURE**

The default profile picture for a user. This should be about 200x200px in size.

The value of this setting must be an absolute or relative URL, suitable for use in an `img` tag.

A default value is provided by [**settings.json**](https://github.com/pwsacademy/around-the-table/blob/master/Configuration/settings.json)

**ATT__GOOGLE__SECRET**

An API key for Google Maps and Places.

A default value is provided by [**settings.json**](https://github.com/pwsacademy/around-the-table/blob/master/Configuration/settings.json). However, the default key is unrestricted and should only be used for development. In a production environment, you should set your own, restricted key.

**ATT__SESSION_SECRET**

A secret used to encrypt the session cookie.

A default value is provided by [**settings.json**](https://github.com/pwsacademy/around-the-table/blob/master/Configuration/settings.json). In a production environment, you should set your own secret. Any random string will do.

## Database

**ATT__DATABASE__URI**

Configures the database connection. This URI should include all required parameters except for the database name.

A default value is provided by [**settings.json**](https://github.com/pwsacademy/around-the-table/blob/master/Configuration/settings.json).

**ATT__DATABASE__NAME**

The database name. 

A default value is provided by [**settings.json**](https://github.com/pwsacademy/around-the-table/blob/master/Configuration/settings.json).

**ATT__DATABASE__SERVICE**

On IBM Cloud, the database is connected as a service and this setting should contain the service name.

This setting is optional and should only be set in a cloud environment. If set, the database connection is loaded from the service instead of **ATT__DATABASE__URI**.

## Localization

**ATT__DEFAULT_COORDINATES__LATITUDE**\
**ATT__DEFAULT_COORDINATES__LONGITUDE**

The default location on which empty maps are centered. Set this to a central location in your area.

A default value is provided by [**settings.json**](https://github.com/pwsacademy/around-the-table/blob/master/Configuration/settings.json).

**ATT__GOOGLE__COUNTRIES**

An array of country codes. Google Places autocompletion results will be limited to these countries.

A default value is provided by [**settings.json**](https://github.com/pwsacademy/around-the-table/blob/master/Configuration/settings.json).

**ATT__LOCALE**

The locale identifier for your area. This is used to localize anything that needs localization, such as views, strings and dates. A list of valid identifiers is available via the `Locale.availableIdentifiers` property.

A default value is provided by [**settings.json**](https://github.com/pwsacademy/around-the-table/blob/master/Configuration/settings.json).

To add support for a new locale, you need to localize the following files:

- **Views/locale** contains the templates used to render the web front-end.
- **Configuration/strings-locale.json** contains all localized strings.\
The [`Strings`](https://github.com/pwsacademy/around-the-table/blob/master/Sources/AroundTheTable/Strings.swift) type provides type-safe access to these strings.

**ATT__TIME_ZONE**

The time zone for your area. This is used to display dates.

A default value is provided by [**settings.json**](https://github.com/pwsacademy/around-the-table/blob/master/Configuration/settings.json).

## Facebook Web Login

To enable Facebook Web Login, you need to create a Facebook application:

- Head over to [developers.facebook.com](https://developers.facebook.com).
- Create a new application.
- Add the Facebook Login product to this app. You can ignore the quick start as we don't use the SDK.
- Find the settings for Facebook Login.
- Verify Web OAuth Login is enabled.
- Add `http://localhost:8080/authentication/facebook/callback` to the list of valid redirect URIs.

Then set the following settings:

**ATT__FACEBOOK__APP**

Your Facebook App ID.

**ATT__FACEBOOK__SECRET**

Your Facebook App Secret.

Default values are provided by [**settings.json**](https://github.com/pwsacademy/around-the-table/blob/master/Configuration/settings.json) but these are only enough to run the app. Facebook Web Login won't work unless you provide your own credentials.

## Cloud Object Storage

Cloud Object Storage is used to cache images returned from BoardGameGeek and Facebook. This avoids deep linking to external servers. There is no need to enable Cloud Object Storage in a development environment, but you should always enable it in a production environment.

See [Deploying to IBM Cloud](https://github.com/pwsacademy/around-the-table/wiki/Deploying-to-IBM-Cloud) for information on how to set up Cloud Object Storage, then set the following settings:

**ATT__COS__BUCKET_URL**

The URL of your bucket.

**ATT__COS__API_KEY**

An API key with permission to create files in your bucket.

Enabling Cloud Object Storage will also enable the corresponding tests.