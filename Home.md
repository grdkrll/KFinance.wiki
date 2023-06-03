# The Goal

The Project was created to allow tracking finances of both a single person and a group of people (that live together in a dorm room, for example)

# Functionality

## Users

* Create a User Account
* Change User Account Data
* Login into an already created Account
* Create a User Account / Login into an Account via Google One Tap Auth

## Transactions

* Create a New Transaction (as both a User alone and a Group)
* Get a Page of Transactions (a partial List of All Transactions) of both a User and a Group (with filtering via Categories and Time Periods)
* Get a Total Sum of Transactions of both a User and a Group (with filtering via Categories and Time Periods)

## Groups

* Create a Group
* Change Group Data
* Join into a Group

# Documentation

To Generate documentation for the project run at the root of the project
```console
./gradlew dokkaHtml
```
> Documentation will be generated in the build/dokka/html folder

# How to run the backend app

In order to run the app you need Google API token and a MySQL database instance.

## I. How to get Google API token

1. Create a project on https://console.cloud.google.com/
2. On APIs & Services -> Credentials tab create two OAuth 2.0 Client IDs: one for Android and one for Web application
3. Create a environmental variable with a name GOOGLE_API_CLIENT_ID and a value of Web application Client ID

## II. How to configure MySQL database

Database configuration can be found and modified in a src/main/kotlin/com/grdkrll/config/DatabaseSettings.kt file.

> Application was run and tested on MySQL 8.0 instance. Stability of other versions is not guaranteed

# Backend API documentation

* User API - https://documenter.getpostman.com/view/25011536/2s93kz4Py1
* Group API - https://documenter.getpostman.com/view/25011536/2s93kz4Ptd
* Transactions API - https://documenter.getpostman.com/view/25011536/2s93kz4Py3

# How to change services URLs

In order to change global URL for each service modify value in route() in src/main/kotlin/com/grdkrll/plugins/Routing.kt file.

In order to change individual URLs for each service change values for needed services in src/main/kotlin/com/grdkrll/controller/router files

# Backend exceptions

All exceptions that can be thrown by the backend can be found in src/main/kotlin/com/grdkrll/model/dto/exception folder. Different folders indicate which service throws the exception