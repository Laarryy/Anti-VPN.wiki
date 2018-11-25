The developer API is fairly simple and straight-forward, so I'll leave you with some basic documentation and some examples.

## Maven
To include the plugin into your Maven project, just use the repository and link below.
```XML
<repository>
  <id>egg82-ninja</id>
  <url>https://www.myget.org/F/egg82-java/maven/</url>
</repository>
```
Link to latest version is available [here](https://www.myget.org/feed/egg82-java/package/maven/me.egg82/antivpn-common).

Make sure to use `<scope>provided</scope>` when adding the dependency!

## Documentation
Get the API instance.
```Java
VPNAPI api = VPNAPI.getInstance();
```
API methods
```Java
long getCurrentSQLTime();
ImmutableMap<String, Optional<Boolean>> testAllSources(String ip); // WARNING: Does not cache results
Optional<Boolean> getSourceResult(String ip, String sourceName); // WARNING: Does not cache results
double consensus(String ip, [boolean expensive]);
boolean cascade(String ip, [boolean expensive]);
```

## Examples
Detect if a provided IP is a VPN (cascade)
```Java
VPNAPI api = VPNAPI.getInstance();
if (api.cascade(playerIp)) {
    // VPN or proxy detected
}
```

Detect if a provided IP is a VPN (consensus)
```Java
VPNAPI api = VPNAPI.getInstance();
if (api.consensus(playerIp) >= threshold) { // Anywhere from 0.0 to 1.0
    // VPN or proxy detected
}
```

See which sources detect a given IP as a VPN
```Java
VPNAPI api = VPNAPI.getInstance();
ImmutableMap<String, Optional<Boolean>> response = api.testAllSources(ip);
for (Map.Entry<String, Optional<Boolean>> kvp : response.entrySet()) {
    // kvp.getKey() is the service name
    // kvp.getValue() is an optional boolean- if not provided, the source gave an error/failure result instead
}
```

Get the most updated result from a specified source
```Java
VPNAPI api = VPNAPI.getInstance();
Optional<Boolean> result = api.getSourceResult(playerIp, "shodan");
if (!result.isPresent()) {
    // Error- ran out of credits, too many attempts, etc etc
    return;
}
if (result.get()) {
    // Do something
} else {
    // Do something else
}
```