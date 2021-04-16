That's simple:
```java
AuthRequest request = MojangAuth.authenticate("example@example.com", "password"); // This will generate Client Token & return AuthRequest on success and APIException if there's an error.
AuthRequest request = MojangAuth.authenticate("example@example.com", "password", "clientToken");

request.getAccessToken(); // get access token
request.getClientToken(); // get client token
request.getProfile(); // get player profile (read Profile)
```

Analog: https://authserver.mojang.com/authenticate