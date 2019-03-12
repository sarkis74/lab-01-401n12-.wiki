### Storing User Passwords Securely

* Hashing: converting password into array of numbers and letters via mathematical(hash) function  
* Salting: adding a long random string of bytes to a password  
* Bcrypt: function that executes an internal hash function many times in a loop

***

### Basic access authentication

* Method for web browser to provide username and password
* Takes place in "Authorization" field name of HTTP header 
* Does not require cookies 


***

### JSON Web Token (JWT) 

* URL-safe means of transmitting information between parties as a JSON object
* Composed of Header, Payload and Signature

**Tokens**  

* Signed tokens verify integrity of claims  
* Encrypted tokens hide those claims  

