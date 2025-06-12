# Open VPN

**OpenVPN is a powerful open-source VPN solution that creates secure point-to-point or site-to-site connections. One of its key features is the ability to mask your real IP address, enhancing online privacy and helping users bypass geo restrictions or censorship by routing traffic through encrypted tunnels.**

By default, when you connect using `.ovpn` config file. The client will do a **Default Gateway Redirection (or 'Route Injection' / 'Route Push' in Open VPN context)** phase.So, your internet network traffic will temporary go through TUNNEL to go outside.

Here is how you can connect to remote VPN without changing default network traffic.


1. Add `route-nopull` to config file.
- This prevent client doing `route push`. Please note: after `route-nopull` config line, no route config command allowed, If you still put a `route` or `push` command - `Options error: option 'route' cannot be used in this context` will appear in log file.


**Assume your config file named `myconfig.ovpn`**
```bash
grep -q "route-nopull" myconfig.ovpn || echo "route-nopull" >> myconfig.ovpn
```

2. Doing connect with client as nomarlly

```bash
openvpn --config myconfig.ovpn
```

3. Test connections

```bash
# this should showing your internet network public IP.
curl api4.ipify.org
# this should be remote OpenVPN IP
curl api4.ipify.org
```