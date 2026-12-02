# m_secure

Proxy detection using proxycheck.io (default) or VPNDetection. Kills users detected as proxies and can log to a channel.
Creates a `SeCuRe` service bot.

Extra deps:
- libcurl
- nlohmann-json

Config:

```conf
module {
	name = "m_secure"

	# Which service checks connecting IPs: "proxycheck" (default) or "vpndetection".
	provider = "proxycheck"

	# Required when provider is "proxycheck".
	proxycheck_api_key = "your-proxycheck-io-key"

	# Optional when provider is "vpndetection", it answers without a key.
	# With a key, the proxy flags are checked as well.
	# Terms: https://vpndetection.io/terms
	# Privacy: https://vpndetection.io/privacy
	#vpndetection_api_key = "your-vpndetection-key"

	# Optional logging channel (SeCuRe bot joins it).
	log_channel = "#services"  # default

	# Optional: whitelist specific server names (space or comma separated).
	whitelist_servers = "irc1.example.net irc2.example.net"

	# Optional: wildcard whitelist, only supports leading "*." style.
	wildcard_server = "*.example.net"
}
```
