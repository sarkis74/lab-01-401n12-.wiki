### JSON Web Token (JWT) Security

1) Signed - anyone can read the contents of the token 

2) Encrypted - only involved parties can read the contents

> Contents in JWT are not inherently secure. There is however a built-in feature for verifying token authenticity. The authorization server adds a signature based on the payload. 

### Signatures

1) Signed using secrets with HMAC or RSA

2) Signatures appended via Hash(payload + secret)

> Two critical steps in using JWT securely in a web application. Send them over an encrypted channel. Verify the signature immediately. JWT is three Base64-URL strings separated by dots. 

![](https://i.imgur.com/kIJCiCU.png)



