# teleport-mtu-fix

Patches to make UniFi Teleport in WiFiman Desktop on Linux work over
connections with a low MTU, such as T-Mobile's cellular network, and to
optionally route only the LAN through the VPN.

The patches apply to the `wg-quick` script that WiFiman Desktop ships in
`/usr/lib/wifiman-desktop/` and were made against WiFiman Desktop 1.3.0.

## The problem

WiFiman Desktop 1.3.0 doesn't set an MTU for the Teleport tunnel, so
`wg-quick` uses the MTU of the local uplink minus 80. That goes wrong in two
ways.

On an uplink with an MTU of 1280, it gives 1200, which is below the minimum
MTU of 1280 that IPv6 requires. The kernel then disables IPv6 on the tunnel
interface, and connecting fails:

- `wg-quick` fails to add the IPv6 default route with
  `RTNETLINK answers: No such device`, and WiFiman reports
  "Failed to start VPN service. Please ensure you have the necessary
  permissions."
- Even when the route is skipped, WiFiman's health check, which runs over the
  tunnel's IPv6 addresses, fails and WiFiman drops the connection.

On a regular 1500-byte link, it gives 1420, which is too large when a lower
MTU further along the path (e.g. a cellular router with an MTU of 1428)
limits the tunnel's packets. Path MTU discovery doesn't work through the
tunnel, so Teleport connects and small packets get through, but connections
to hosts on the LAN stall as soon as full-size packets are sent.

## The patches

The two patches are independent: either can be applied on its own or on top
of the other, in any order.

- [`wg-quick-low-mtu.patch`](patches/wg-quick-low-mtu.patch): always sets
  the tunnel's MTU to 1280, the IPv6 minimum, which fits through common
  cellular paths. When the computed MTU is even lower, also applies it to the
  IPv4 routes to avoid fragmentation, and keeps IPv6 routes off the tunnel.
- [`wg-quick-lan-only.patch`](patches/wg-quick-lan-only.patch): if
  `/etc/wifiman-desktop/lan-routes` lists any networks, routes only those
  through the tunnel instead of all traffic.

Without the MTU patch, the LAN-only patch runs into the same MTU problems
described above.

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

## Connection failures caused by Docker networks

Two bugs in WiFiman Desktop can make connecting fail intermittently on
computers with Docker's bridge networks, even when no container uses them.
They occur with or without the patches:

- Network discovery scans every network the computer is connected to, and
  leaks a UDP socket for each address it probes. On large networks, such as
  Docker's default /16 bridge networks, this takes up so many ports that the
  tunnel's port is often already in use, and `wg-quick` fails with
  `RTNETLINK answers: Address already in use`. If
  `sudo ss -uanp | grep -c wifiman-desktop` counts thousands of sockets,
  you're hitting this bug. Restarting the `wifiman-desktop` service frees
  them until the next discovery run.
- When setting up the connection, WiFiman sometimes picks the address of a
  Docker bridge as the local end, even if the bridge isn't connected to
  anything. The tunnel then comes up but passes no traffic, and WiFiman drops
  it after about 10 seconds. The daemon log,
  `/usr/lib/wifiman-desktop/wifiman-desktop.log`, then shows
  `Got connection 172.17.0.1:...` followed by `TELEPORT_UDP_ECHO_FAILED`.
  Reconnecting usually picks the right address.

Removing unused Docker networks (`docker network prune`) and disabling
Docker's default bridge (`"bridge": "none"` in `/etc/docker/daemon.json`, if
no container relies on it) avoids both.

## Legacy

The [legacy script](legacy/) worked around a tunnel MTU of 1420 being too
large for some cellular networks, by clamping the MTU of the routes added by
Teleport, and could be run automatically from a udev rule. It doesn't help
with WiFiman Desktop 1.3.0 on uplinks with an MTU of 1280, because connecting
fails before the routes exist.

## License

The patches are [GPL-2.0-only](LICENSE), like the `wg-quick` script they
apply to. The [legacy script](legacy/) is GPL-2.0-or-later.
