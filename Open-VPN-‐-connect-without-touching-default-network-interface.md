# OpenVPN - connect without touching default network interface

**OpenVPN is a powerful open-source VPN solution that enables secure point-to-point or site-to-site connections. One of its key features is the ability to mask your real IP address, enhancing online privacy and helping users bypass geo-restrictions or censorship by routing traffic through encrypted tunnels.**

By default, when you connect using a `.ovpn` configuration file, the client performs a phase known as **Default Gateway Redirection** (also referred to as **Route Injection** or **Route Push** in the OpenVPN context). During this phase, your internet traffic is temporarily routed through the encrypted VPN tunnel.

### Connect to OpenVPN without redirecting default internet traffic

If you want to connect to the remote VPN server **without changing your default gateway or internet traffic**, follow the steps below:

---

### 1. Add `route-nopull` to the config file

This option prevents the client from applying any route settings pushed by the server.

> ⚠️ Note: Once `route-nopull` is set, **no further `route` or `push` directives are allowed** in the config. Otherwise, you will encounter an error like:
> `Options error: option 'route' cannot be used in this context`

**Assuming your config file is named `myconfig.ovpn`:**

```bash
grep -q "route-nopull" myconfig.ovpn || echo "route-nopull" >> myconfig.ovpn
```

---

### 2. Connect to the VPN as usual

```bash
openvpn --config myconfig.ovpn
```

---

### 3. Verify the connection

```bash
# Display the routing table
ip route show

# On Windows, use:
# route PRINT

# Identify the VPN interface (usually 'tun0')

# Check public IP over the default interface
curl api4.ipify.org

# Check public IP over the VPN tunnel
curl --interface tun0 api4.ipify.org
```