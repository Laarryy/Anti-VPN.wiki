## Storage
The "storage" section is how Anti-VPN stores long-term data. Let's break the section down.

```YAML
storage:
```
The "method" is how the data will be stored. The current storage methods are outlined [here](https://github.com/egg82/AntiVPN/wiki/Installation#storage).
```YAML
  method: 'sqlite'
```
The "data" section gives a way to connect to a remote database and defines how the data is organized. You may specify a remote database address, username, password, whether or not to use SSL, and in the case of MongoDB the connection prefix and uri.

You may also specify the database name (which in the case of remote databases will need to be created first) and table prefix (in case you want to use a "global" database.)
```YAML
  data:
    address: '127.0.0.1:3306'
    database: 'avpn'
    prefix: 'antivpn_'
    username: ''
    password: ''
    ssl: false

    mongodb:
      collection-prefix: ''
      connection-uri: ''
```
The "settings" section allows setting the number of connections in the pool and various connection timeout, lifetime, and encoding settings.

The "max-pool-size" is the maximum number of connections the plugin will make to a given database. The "min-idle" is the minimum number of connections the plugin will keepalive after non-use. It's generally good practice to keep these two numbers the same.

The "max-lifetime" is how long a connection will live for before being re-created, and "timeout" is how long the plugin will wait before giving up on a new connection. Generally, you won't need to touch these, but if your database setup is different then you may want to have a second look.

Similarly, the "properties" section defines what encoding to use and whether or not to use Unicode. Generally, you won't need to change these, but they're here if you do.
```YAML
  settings:
    max-pool-size: 2
    min-idle: 2
    max-lifetime: 1800000 # 30 minutes
    timeout: 5000 # 5 seconds

    properties:
      unicode: true
      encoding: 'utf8'
```

## Redis/RabbitMQ
The "Redis" and "RabbitMQ" sections allow you to connect to an existing Redis or RabbitMQ installation so they may be used for cache storage or to push instant updates across servers.

If you use Redis, set "enabled" here to true and fill in the address (+port, if needed) and password (if needed) for the Redis installation.
```YAML
redis:
  enabled: false
  address: '127.0.0.1:6379'
  password: ''
```
If you use RabbitMQ, set "enabled" here to true and fill in the address (+port, if needed) and username/password for the Rabbit installation.
```YAML
rabbitmq:
  enabled: false
  address: '127.0.0.1:5672'
  username: 'guest'
  password: 'guest'
```

## Sources
Sources are how the plugin determines whether or not an IP is "bad"- sadly, the plugin itself is not magical and does not automatically "know" anything about a player or their IP. Instead, when a player logs in it grabs their IP and sends it off to various sources which then return a result- "good" or "bad"- which the plugin then stores and uses itself.

```YAML
sources:
```
The "cacheTime" defines how long to keep IP results for before forcibly fetching new results from sources. As the internet changes frequently, keeping these values for too long may give you bad results. However, not keeping these values for long enough will force the plugin to continually fetch new results and will run you out of source credits (or make the sources very angry with you) very quickly.
```YAML
  cacheTime: '6hours'
```
The "order" is used in "cascade" mode ([explained below](https://github.com/egg82/AntiVPN/wiki/Configuration#Action)). The default order represents "best-to-worst" as tested by myself, but you may change it if you wish.
```YAML
  order:
  - 'iphub'
  - 'proxycheck'
  - 'iphunter'
  - 'getipintel'
  - 'ipqualityscore'
  - 'vpnblocker'
  - 'teoh'
  - 'shodan'
  - 'ipwarner'
```
The sections below outline various sources for your use. Each section will be slightly different due to the way the services work, but the config does a good job at explaining what each option does. Each source will also have an "enabled" option defining whether or not to actually use the source.

You'll also notice that each source section has a header with some numbers. These numbers represent the overall "accuracy" of each source as tested on the dates provided.
```YAML
  X:
    enabled: false
    Y: ''
    Z: 1
```

## Action
This section defines whether or not the plugin will take automatic action on players using VPNs or proxies, and how it will do so.

```YAML
action:
```

When the "kick-message" is set the plugin will kick the player with the defined message.

When the "command" is set the plugin will run the command specified as the console user. You may use "%player%" in place of the player's real name, and "%uuid%" in place of the player's UUID when creating the command to be run.

If both are set, the command will always run **before** the player is kicked.

If you set "kick-message" to an empty value AntiVPN won't kick players. Similarly, if you set the "command" to an empty string the system won't run any command.

```YAML
  kick-message: '&cPlease disconnect from your proxy or VPN before re-joining!'
  command: ''
```

The algorithm determines how the sources for the default action are to be used. The options are "cascade" or "consensus".

* When using "cascade" mode, the plugin will run through all the enabled, valid sources [defined above](https://github.com/egg82/AntiVPN/wiki/Configuration#Sources) one by one and check each as it goes. Once a result is found, it uses that result to determine the validity of an IP (whether or not it's "good" or "bad")

  For example, if you have the default order (iphub, proxycheck, getipintel, etc) it will first check iphub. If iphub returns a "failure" result (service is down, ran out of "credits", etc) it will then check proxycheck. It will continue down this list until a source finally responds with a valid result, telling the plugin whether or not the given IP is "good " or "bad".

* When using "consensus" mode the plugin will request a result from every enabled, valid source [defined above](https://github.com/egg82/AntiVPN/wiki/Configuration#Sources) at the same time. Once every source has returned with a result, it will then check the ratio of "good" results vs "bad" results to determine the validity of an IP (whether or not it's "good" or "bad")

  For example, if you have only iphub and proxycheck enabled, it will send a request to both of the sources. If iphub says the IP is "bad" and proxycheck says "good" the result will be 0.5 or 50%. If both return "bad" the result will be 1.0 or 100%. Similarly, if both return "good" the result will be 0.0 or "0%"

  If a service returns a "failure" result (service is down, ran out of "credits", etc) it will not count towards the final result. For example, if you have only iphub and proxycheck enabled and iphub returns a "failure" then only proxycheck's result will actually be considered.
```YAML
  algorithm:
    method: 'cascade'
```
The "min-consensus" is used with "consensus" mode above. If the returned result is greater than or equal to this number, the IP is considered to be "bad" and the default action is taken against the player.

For example, if the min-consensus is set to 0.6 then at least 60% of the sources must agree that the IP is "bad" before taking action on the player.
```YAML
    min-consensus: 0.6
```
The "ignore" list is a list of IPs to ignore when deciding to check players. This will skip checking for any player that connects from any IP defined here.
```YAML
  ignore:
  - '127.0.0.1'
  - 'localhost'
  - '::1'
```

## General
These are some general/misc options that you may or may not want to play with.

The "cacheTime" defines how long IPs and results are kept in memory for. This is useful for preventing many sequential lookups to the database or Redis from a single player constantly re-connecting to the server. Generally, the in-memory cache will expire itself, but it's good to keep this time low in case there are any problems with desync or results becoming stale.
```YAML
cacheTime: '1minute'
```
Enabling "debug" will tell the plugin to print a LOT more information about its actions to the console. This is very useful when debugging the plugin or trying to figure out why you're getting a particular result from a particular player.
```YAML
debug: false
```
The "threads" option tells the plugin how many threads should be used in total when contacting the sources. Generally, 4 is a good number, but more threads can mean less time spent waiting for results. Or it can be terrible for performance. Consult a good Java programmer before changing this value.
```YAML
threads: 4
```
This section defines whether or not the plugin will send usage and error stats to the author. Usage stats are provided to [bstats](https://bstats.org/) and error reports are sent to [GameAnalytics](https://gameanalytics.com/).
```YAML
stats:
  usage: true
  errors: true
```
This section defines whether or not the plugin checks for updates, and whether or not players with the "avpn.admin" permission node are notified of updates on login.
```YAML
update:
  check: true
  notify: true
```