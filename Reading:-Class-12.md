### 1) OAuth 2

Roles:

1) Client trying to access user account  
2) API used to access user resource  
3) Authorization server where user accepts or denies request  
4) User who is resource owner


### 2) Creating app

1) Register app basic information with service resources(user)  
2) Register app redirect URI with service resources(user)  
3) Obtaining client ID and secret from service resources(used to build login URLs)

### 3) Authorization from user  

Authorization grant types:  

1) Authorization code  
2) Password  
3) Client credentials  
4) Implicit  

                                                                         
Authorization request example:  
 
`https://authorization-server.com/auth?response_type=code&`
  `client_id=CLIENT_ID&redirect_uri=REDIRECT_URI&scope=photos&state=1234zyx`

Token exchange example:  
 
`POST https://api.authorization-server.com/token`  
  `grant_type=authorization_code&`  
`code=AUTH_CODE_HERE&`  
`redirect_uri=REDIRECT_URI&`  
`client_id=CLIENT_ID&`  
`client_secret=CLIENT_SECRET`

***
  

![](https://i.imgur.com/C0yjv0c.png)



