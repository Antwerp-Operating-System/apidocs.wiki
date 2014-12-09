# AOS API Docs

Welcome to the official documentation of the AOS publicly available API's.

## Getting OAuth access
You will need an OAuth keypair (client ID and client secret) - which can be obtained by filling in this form http://opendata.antwerpen.be/aanvraag-token

You will need :

* A callback URL. This is the URL where the authentication code or OAuth tokens will be sent to. For development purposes, we will set a default callback URL to ```http://localhost:3000/callback``` so you can test on your local machine.
* Application name. Supply a sort name for your application. Application names are on a first come first serve basis.
* First and Lastname of the person requesting access
* A copy of your EID data (PDF)

## Using your OAuth tokens
We have compiled a little HOWTO right here : https://github.com/Antwerp-Operating-System/apidocs/wiki/API-Reference

## API index

Services base endpoint is ```https://services.antwerpen.be/api```

Name  | Description
------------- | -------------
/user/0.0.1/me  | Returns information about the currently logged in user

## Contributing
You are encouraged to contribute to this repository. Please issue a pull-request on the repo you want to contribute to, and we will review your changes.

## Disclaimer
All offered services are subject to the AOS disclaimer, which can be found here : http://opendata.antwerpen.be/gebruiksvoorwaarden-en-privacybeleid