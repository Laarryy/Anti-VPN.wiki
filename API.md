The developer API is fairly simple and straight-forward, so I'll leave you with some basic documentation and some examples.

## Maven
To include the plugin into your Maven project, just use the repository and link below.
```XML
<repositories>
  <repository>
    <id>egg82-nexus</id>
    <url>https://nexus.egg82.me/repository/maven-releases/</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>me.egg82</groupId>
    <artifactId>antivpn-api</artifactId>
    <version>LATEST-VERSION</version>
    <scope>provided</scope>
  </dependency>
</dependencies>
```
Link to the latest version is available [here](https://nexus.egg82.me/service/rest/repository/browse/maven-releases/me/egg82/antivpn-api/).

## Examples

### Get the API instance.
```Java
VPNAPI api = VPNAPIProvider.getInstance();
```

### IP manager
```Java
IPManager ipManager = VPNAPIProvider.getInstance().getIPManager();

// Get consensus value for an IP, using Anti-VPN's cache
try {
  return ipManager.consensus(ip, true)
           .exceptionally(this::handleException)
           .join() >= ipManager.getMinConsensusValue();
} catch (CompletionException ignored) { }
catch (APIException ex) {
  logger.error(ex.getMessage());
}

// Get cascade value for an IP, using Anti-VPN's cache
try {
  return ipManager.cascade(ip, true)
           .exceptionally(this::handleException)
           .join();
} catch (CompletionException ignored) { }

// Kick a player and/or run configured commands for VPN usage
if (!ipManager.kickForVpn(player.getName(), player.getUniqueId(), player.getAddress())) {
  logger.warn("Could not kick player/run commands for VPN usage.");
}
```

### Player manager
```Java
PlayerManager playerManager = VPNAPIProvider.getInstance().getPlayerManager();

// Get MCLeaks result for a player, using Anti-VPN's cache
try {
  return playerManager.checkMcLeaks(v, true)
           .exceptionally(this::handleException)
           .join();
} catch (CompletionException ignored) { }

// Kick a player and/or run configured commands for MCLeaks usage
if (!playerManager.kickForMcLeaks(player.getName(), player.getUniqueId(), player.getAddress())) {
  logger.warn("Could not kick player/run commands for MCLeaks usage.");
}
```

### Source manager
```Java
SourceManager sourceManager = VPNAPIProvider.getInstance().getSourceManager();
```

### Event bus
```Java
MBassador<VPNEvent> eventBus = VPNAPIProvider.getInstance().getEventBus();
```