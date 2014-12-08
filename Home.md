# AOS API Docs

Welcome to the official documentation of the AOS publicly available API's.

## Getting OAuth access
You will need an OAuth keypair (client ID and client secret) - which can be obtained by filling in this form http://opendata.antwerpen.be/aanvraag-token

You will need :

* A callback URL. This is the URL where the authentication code or OAuth tokens will be sent to. For development purposes, we will set a default callback URL to ```http://localhost:3000/callback``` so you can test on your local machine.
* Application name. Supply a sort name for your application. Application names are on a first come first serve basis.
* First and Lastname of the person requesting access
* A copy of your EID data (PDF)

## Getting started
We have compiled some examples to get started

### NodeJS + Express authentication example
#### summary
This example is a hello-world implementation of an OAuth Authorisation code grant. It can be used to use the identity of a user in your app, and have your app perform API calls in the users' name.

#### code
https://github.com/Antwerp-Operating-System/nodejs_expressjs_oauth


### Polymer example
#### summary
This example shows how to use OAuth using an Implicit Grant Type.
It is less secure, and should be used for read-only access to the API. It does not require a backend - runs completely in the browser.

#### code
https://github.com/Antwerp-Operating-System/js_polymer_oauth


## Contributing
You are encouraged to contribute to this repository. Please issue a pull-request on the repo you want to contribute to, and we will review your changes.

## Disclaimer
All offered services are subject to the AOS disclaimer, which can be found here : http://opendata.antwerpen.be/gebruiksvoorwaarden-en-privacybeleid