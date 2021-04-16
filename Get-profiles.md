```java
Profile[] profiles = MojangAPI.getProfiles(new String[] {"MrAlisYT", "jeb_", "notch"});
```
If player don't exist, it won't be returned.

Analog: `POST https://api.mojang.com/profiles/minecraft`