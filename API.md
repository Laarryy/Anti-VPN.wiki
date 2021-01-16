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

## Documentation
Get the API instance.
```Java
ExternalAPI api = ExternalAPI.getInstance();
```
API methods
```Java
Map<String, Optional<Boolean>> testAllSources(String ip) throws APIException; // WARNING: Does not cache results
boolean getSourceResult(String ip, String sourceName) throws APIException; // WARNING: Does not cache results
boolean cascade(String ip) throws APIException;
double consensus(String ip) throws APIException;
boolean isMCLeaks(UUID playerID) throws APIException;
```

## Examples
Detect if a provided IP is a VPN (cascade)
```Java
ExternalAPI api = ExternalAPI.getInstance();
try {
    if (api.cascade(playerIP)) {
        // VPN or proxy detected
    }
} catch (APIException ex) {
    // Handle exception
}
```

Detect if a provided IP is a VPN (consensus)
```Java
ExternalAPI api = ExternalAPI.getInstance();
try {
    if (api.consensus(playerIP) >= threshold) { // Anywhere from 0.0 to 1.0
        // VPN or proxy detected
    }
} catch (APIException ex) {
    // Handle exception
}
```

Detect if a player is using an MCLeaks account
```Java
ExternalAPI api = ExternalAPI.getInstance();
try {
    if (api.isMCLeaks(playerID)) {
        // MCLeaks account detected
    }
} catch (APIException ex) {
    // Handle exception
}
```

See which sources detect a given IP as a VPN
```Java
ExternalAPI api = ExternalAPI.getInstance();
try {
    Map<String, Optional<Boolean>> response = api.testAllSources(playerIP);
    for (Map.Entry<String, Optional<Boolean>> kvp : response.entrySet()) {
        // kvp.getKey() is the service name
        // kvp.getValue() is an optional boolean- if not provided, the source gave an error/failure result instead
    }
} catch (APIException ex) {
    // Handle exception
}
```

Get the most updated result from a specified source
```Java
ExternalAPI api = ExternalAPI.getInstance();
try {
    if (api.getSourceResult(playerIP, "shodan")) {
        // VPN or proxy detected
    }
} catch (APIException ex) {
    // Error- ran out of credits, too many attempts, etc etc
}
```