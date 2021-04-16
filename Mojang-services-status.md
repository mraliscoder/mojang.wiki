Get status of all Mojang services:
```java
MojangAPI.getStatuses();
```

Get status of Mojang service:
```java
MojangAPI.getStatus(MojangAPI.StatusService.MINECRAFT_NET); // minecraft.net
MojangAPI.getStatus(MojangAPI.StatusService.SESSION); // session.minecraft.net
MojangAPI.getStatus(MojangAPI.StatusService.ACCOUNT); // account.mojang.com
MojangAPI.getStatus(MojangAPI.StatusService.AUTH_SERVER); // authserver.mojang.com
MojangAPI.getStatus(MojangAPI.StatusService.SESSION_SERVER); // sessionserver.mojang.com
MojangAPI.getStatus(MojangAPI.StatusService.API); // api.mojang.com
MojangAPI.getStatus(MojangAPI.StatusService.TEXTURES); // textures.minecraft.net
MojangAPI.getStatus(MojangAPI.StatusService.MOJANG_COM); // mojang.com
```

Values:
```java
MojangAPI.StatusCode.GREEN; // all OK
MojangAPI.StatusCode.YELLOW; // some problems there
MojangAPI.StatusCode.RED // problems...
```

Analog: https://status.mojang.com/check