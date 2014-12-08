# AOS API Docs

Here we will post the documentation of the AOS publicly available API's.

## Getting OAuth access
You will need an OAuth keypair (client ID and client secret) - which can be obtained by filling in this form http://opendata.antwerpen.be/aanvraag-token

You will need :

* A callback URL. This is the URL where the authentication code or OAuth tokens will be sent to. For development purposes, we will set a default callback URL to ```http://localhost:3000/callback``` so you can test on your local machine.
* Application name. Supply a sort name for your application. Application names are on a first come first serve basis.
* First and Lastname of the person requesting access
* A copy of your EID data (PDF)