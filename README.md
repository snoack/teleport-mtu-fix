# teleport-mtu-fix

Patches to make UniFi Teleport in WiFiman Desktop on Linux work over
connections with a low MTU, such as T-Mobile's cellular network, and to
optionally route only the LAN through the VPN.

The patches apply to the `wg-quick` script that WiFiman Desktop ships in
`/usr/lib/wifiman-desktop/` and were made against WiFiman Desktop 1.3.0.

## The problem

WiFiman Desktop 1.3.0 doesn't set an MTU for the Teleport tunnel, so
`wg-quick` uses the uplink's MTU minus 80. On an uplink with an MTU of 1280,
that gives 1200, which is below the minimum MTU of 1280 that IPv6 requires.
The kernel then disables IPv6 on the tunnel interface, and connecting fails:

- `wg-quick` fails to add the IPv6 default route with
  `RTNETLINK answers: No such device`, and WiFiman reports
  "Failed to start VPN service. Please ensure you have the necessary
  permissions."
- Even when the route is skipped, WiFiman's health check, which runs over the
  tunnel's IPv6 addresses, fails and WiFiman drops the connection.

## The patches

The two patches are independent: either can be applied on its own or on top
of the other, in any order.

- [`wg-quick-low-mtu.patch`](patches/wg-quick-low-mtu.patch): when the tunnel
  MTU would be below 1280, sets the interface to 1280 so that IPv6 keeps
  working, applies the real MTU to the IPv4 routes to avoid fragmentation,
  and keeps IPv6 routes off the tunnel. Above 1280, `wg-quick` behaves as
  before.
- [`wg-quick-lan-only.patch`](patches/wg-quick-lan-only.patch): if
  `/etc/wifiman-desktop/lan-routes` lists any networks, routes only those
  through the tunnel instead of all traffic.

On a low-MTU uplink, the LAN-only patch needs the MTU patch too, or WiFiman's
health check fails as described above.

## Usage

Apply the patches you want:

```sh
sudo patch /usr/lib/wifiman-desktop/wg-quick patches/wg-quick-low-mtu.patch
sudo patch /usr/lib/wifiman-desktop/wg-quick patches/wg-quick-lan-only.patch
```

The changes take effect the next time Teleport connects. Updating or
reinstalling WiFiman Desktop replaces `wg-quick`, so the patches need to be
applied again afterwards. To undo a patch, run the same command with `-R`.

## LAN-only mode

With the LAN-only patch applied, list the networks to route through the
tunnel in `/etc/wifiman-desktop/lan-routes`, one per line. Lines starting with
`#` are ignored:

```sh
sudo mkdir -p /etc/wifiman-desktop
echo 192.168.1.0/24 | sudo tee /etc/wifiman-desktop/lan-routes
```

Delete the file or comment out all its lines to route all traffic through
the tunnel again. DNS queries still go to the DNS server provided by Teleport
through the tunnel, so that local domain names on the LAN resolve.

## Port conflicts caused by WiFiman's network discovery

If connecting still fails intermittently, check how many sockets WiFiman has
open:

```sh
sudo ss -uanp | grep -c wifiman-desktop
```

If that's in the thousands, you're hitting a bug in WiFiman Desktop that
occurs with or without the patches: its network discovery scans every network
the computer is connected to, and leaks a UDP socket for each address it
probes. On large networks, such as Docker's default /16 bridge networks, this
takes up so many ports that the tunnel's port is often already in use, and
`wg-quick` fails with `RTNETLINK answers: Address already in use`.

Removing unused Docker networks or configuring Docker to use smaller ones
reduces this, and restarting the `wifiman-desktop` service frees the leaked
sockets.

## Legacy

Older versions of WiFiman Desktop used an MTU of 1420 for Teleport, which is
too large for some cellular networks and made the connection unusably slow.
The [legacy script](legacy/) worked around that by clamping the MTU of the
routes added by Teleport, and could be run automatically from a udev rule. It
doesn't help with WiFiman Desktop 1.3.0, because connecting fails before the
routes exist.
