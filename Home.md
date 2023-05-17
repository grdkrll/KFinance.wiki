# Welcome to the KFinance wiki!

## How to run the backend app
In order to run the app you need Google API token and a MySQL database instance.
### I. How to get Google API token
1. Create a project on https://console.cloud.google.com/
2. On APIs & Services -> Credentials tab create two OAuth 2.0 Client IDs: one for Android and one for Web application
3. Create a environmental variable with a name GOOGLE_API_CLIENT_ID and a value of Web application Client ID
### II. How to configure MySQL database
Database configuration can be found and modified in a src/main/kotlin/com/grdkrll/config/DatabaseSettings.kt file.
> Application was run and tested on MySQL 8.0 instance. Stability of other versions is not guaranteed

## Backend API documentation
* User API - https://documenter.getpostman.com/view/25011536/2s93kz4Py1
* Group API - https://documenter.getpostman.com/view/25011536/2s93kz4Ptd
* Transactions API - https://documenter.getpostman.com/view/25011536/2s93kz4Py3
