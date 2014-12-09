
## API index

The services base endpoint is ```https://services.antwerpen.be/api``` 

Following endpoints are available

Service Name  | Description
------------- | -------------
[[user|/user]]  | Returns information about the currently logged in user

Before accessing a service endpoint, you should have an OAuth bearer token to add in the header of your request.
The token allows you to make requests to the API on a behalf of a user.
You must pass the token in the Authorization header.

```
Authorization: Bearer xxxxxxxxxxxxxxxxxxxxx
```

For example, in curl you can set the Authorization header like this:

```
curl -H "Authorization: Bearer OAUTH-TOKEN" https://services.antwerpen.be/api/user/0.0.1/me
```


#Starting your OAuth flow
There are 2 flows available, the ```Authorization Code Grant``` and the ```Implicit Grant``` We will describe each flow below.

## Authorisation code grant
This grant is suitable where the resource owner is a user and they are using a client which is allows a user to interact with a website in a browser. 
( http://alexbilbie.com/2013/02/a-guide-to-oauth-2-grants/ )


### 1. Your app redirect users to the OAuth authentication screen
```
GET https://services.antwerpen.be/authorize
```
Parameters

 * redirect_uri : the redirect URI where the code/token should be sent. 
 * response_type : the response type ( code )
 * client_id : The client ID you obtained by registration of your application
 
 Example:
 
 ```
 <a href="https://services.antwerpen.be/authorize?redirect_uri=http%3A%2F%2Flocalhost%3A9000%2Findex.html&amp;scope=&amp;response_type=code&amp;client_id=xxxxxxxxxxxxxxxxxxxx">&gt; Aanmelden met A-profiel</a>
 ```

### 2. services.antwerpen.be redirects back to your site 
If the user accepts your request, services.antwerpen.be redirects to your callback URL with a temporary code - which can be used to authenticate API requests.

```
http://localhost:9000/index.html#code=xxxxxxxxxxxxxxxxxxxxx
```

URL parameters

 * code : your temporary code

### 3. exchange the code for an authentication token 

Your server code should now exchange your code for an authentication token.

```
POST https://services.antwerpen.be/token
```
Parameters
 
 * code : the code you received in step 2
 * redirectURI : the redirection URL where to receive the access token.

Upon success - you will receive a JSON payload containing the access_token.

```
{
  "scope": "default",
  "token_type": "bearer",
  "expires_in": 2428,
  "refresh_token": "xxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "access_token": "xxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

### 4. Use the access token to access the API


## Implicit grant
The purpose of the implicit grant is for use by clients which are not capable of keeping the client’s own credentials secret; for example a JavaScript only application. ( http://alexbilbie.com/2013/02/a-guide-to-oauth-2-grants/ )
### 1. Your app redirect users to the OAuth authentication screen
```
GET https://services.antwerpen.be/authorize
```
Parameters

 * redirect_uri : the redirect URI where the code/token should be sent. 
 * response_type : the response type ( token )
 * client_id : The client ID you obtained by registration of your application

Example:
 
 ```
 <a href="https://services.antwerpen.be/authorize?redirect_uri=http%3A%2F%2Flocalhost%3A9000%2Findex.html&amp;scope=&amp;response_type=token&amp;client_id=xxxxxxxxxxxxxxxxxxxx">&gt; Aanmelden met A-profiel</a>
 ```


### 2. services.antwerpen.be redirects back to your site 
If the user accepts your request, services.antwerpen.be redirects back to your site with an access_token - which can be used to authenticate API requests.

```
http://localhost:9000/index.html#access_token=xxxxxxxxxxxxxxxxxxxxx&expires_in=3600
```

URL parameters

 * access_token : the OAuth access token 
 * expires_in : validity of the token in seconds

### 3. Use the access token to access the API

