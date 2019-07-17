## Sources

## Errors
`Cascade had no valid/usable sources.` or `Consensus had no valid/usable sources.`

This means one of several things:
* You've run out of "credits" with each source you have enabled (most likely)
* You don't have a valid **outbound** internet connection (DNS/firewall issues, somewhat-likely)
* All of the sources you've enabled in the config have returned errors (unlikely)

Test your sources with `/avpn test <ip>` - you will likely see all of them return with the message `"Source error"`

In order to fix this, [check each source you have enabled in the configuration file](https://github.com/egg82/AntiVPN/wiki/Configuration#Sources) and see if you've run out of "credits" with each source. In the most likely scenario, you have too many players logging in (your network is too large for the sources you currently have). You will either require more sources to be enabled or API keys with larger limits with sources you currently have enabled. It is recommended that you do both. Then double-check your outbound internet if you can, and re-load the plugin.

**tl;dr [Modify the config.yml file to enable more sources and/or add API keys with larger limits.](https://github.com/egg82/AntiVPN/wiki/Configuration#Sources) Also check your outbound firewall/DNS if you can.**