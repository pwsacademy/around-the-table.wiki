[work in progress]

This page explains how the project is configured and lists the available settings.

## Sources

Settings are loaded from two sources:

- [**Configuration/settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json) contains default settings suitable for a development environment.
- Environment variables provide private settings, such as API tokens, and are used to overwrite default settings.

Settings follow these naming conventions:

- Names are written in all caps.
- Underscores are used as word separators.
- Double underscores are used as separators for nested settings.
- All settings are prefixed with **ATT** to avoid conflicts with other environment variables.

The [`Settings`](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Settings.swift) type provides a type-safe wrapper around these settings. It uses the [Configuration](https://github.com/IBM-Swift/Configuration) package to load and merge both sources.

## Basic settings

**ATT__CUSTOM_DOMAIN**

If you've deployed an instance to production and have configured a custom domain name, set it here. The [forwarding middleware](https://github.com/svanimpe/around-the-table/blob/master/Sources/AroundTheTable/Middleware/ForwardingMiddleware.swift) will then forward all requests to this custom domain name.

The value of this setting must not include a protocol, as this is handled elsewhere. An example value is `www.rond-de-tafel.be`.

This setting is optional and should only be configured in production environments.

**ATT__DEFAULT_GAME_PICTURE**

A placeholder image for games that lack a cover image. This should be about 500x500px in size.

The value of this setting must be an absolute or relative URL, suitable for use in an `img` tag.

**ATT__DEFAULT_GAME_THUMBNAIL**

A thumbnail version of the previous image. This should be about 200x200px in size.

The value of this setting must be an absolute or relative URL, suitable for use in an `img` tag.

**ATT__DEFAULT_PROFILE_PICTURE**

The default profile picture for a user. This should be about 200x200px in size.

The value of this setting must be an absolute or relative URL, suitable for use in an `img` tag.

**ATT__GOOGLE__SECRET**

An API key for Google Maps and Places.

A default value is provided by [**settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json). However, this key is unrestricted and should only be used for development.

In a production environment, you should overwrite this key with your own, restricted key.

**ATT__SESSION_SECRET**

A secret used to encrypt the session cookie.

A default value is provided by [**settings.json**](https://github.com/svanimpe/around-the-table/blob/master/Configuration/settings.json).

In a production environment, you should overwrite this. Any random string will do.

## Database

**ATT__DATABASE__URI** "mongodb://localhost:27017/"
**ATT__DATABASE__NAME** "aroundthetable-dev"
**ATT__DATABASE__SERVICE**


## Localization

**ATT__DEFAULT_COORDINATES__LATITUDE**
**ATT__DEFAULT_COORDINATES__LONGITUDE**

**ATT__GOOGLE__COUNTRIES**

**ATT__LOCALE**
**ATT__TIME_ZONE**

## Facebook Web Login

**ATT__FACEBOOK__APP**
**ATT__FACEBOOK__SECRET** placeholder

## Cloud Object Storage

**ATT__COS__API_KEY**
**ATT__COS__BUCKET_URL**