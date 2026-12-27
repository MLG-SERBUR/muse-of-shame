# DNS outage postmortem (2026-12-19)

Source gist: https://gist.github.com/MLG-SERBUR/5835635996c59241a6d89839b861c7f5

# DNS/network postmortem

**Window:** 2026-12-19, 3:05–3:44 p.m. PST (UTC-08:00).

**Impact:** Paseo was confirmed unreachable through its relay, and Matrix Robobot was unavailable. `pfbots` repeatedly failed Discord WebSocket reconnects. Mastodon stayed partly reachable, but OpenResty logged repeated refusals from web and streaming backends; containers remained healthy.

**Cause:** DNS failed. Matrix Robobot logged `UnresolvedAddressException`; Docker logged external DNS timeouts; Cloudflared timed out resolving its relay host. VS Code Tunnel logged GitHub API DNS failures, while its existing relay kept sending WebSocket pongs.

**Why some access worked:** Tunnel services had live relay sessions. Mastodon’s proxy still served some requests, but its logs show backend failures, so it was degraded too.

**Recovery:** Public DNS was set at 3:40 p.m. PST. Cloudflare, Google, and OpenDNS IPv4/IPv6 resolvers are now in Netplan; DHCP DNS remains enabled.

**Unconfirmed:** Mastodon’s backend refusals were not DNS errors. Paseo’s daemon stayed running, but available logs do not explain why its relay was unreachable.
