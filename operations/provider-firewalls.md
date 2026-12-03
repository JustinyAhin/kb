# Provider firewalls

Checked: 2026-12-03 against `hcloud` 1.70 (`--help` only). The Cloudflare Tunnel part is not tested.

A provider firewall filters traffic before it reaches the server. Docker cannot get past it.
Use one on each server that runs Docker. UFW alone does not block Docker published ports.
For the server setup, see [Ubuntu VPS setup with Tailscale SSH](vps-tailscale-setup.md).
For Docker ports and loopback publishing, see [Docker and application ports](vps-tailscale-setup.md#docker-and-application-ports).

## Hetzner Cloud

Prerequisites:

- A Hetzner Cloud API token with write access, in a password manager.
- A working Tailscale SSH connection and the provider console.

Allow only the public services that you need. This example allows HTTPS and
direct Tailscale connections.
Give the token to each `hcloud` command in its own environment. Do not `export` it into the shell:

```bash
cat > fw-rules.json <<'EOF'
[
  {"direction": "in", "protocol": "tcp", "port": "80", "source_ips": ["0.0.0.0/0", "::/0"]},
  {"direction": "in", "protocol": "tcp", "port": "443", "source_ips": ["0.0.0.0/0", "::/0"]},
  {"direction": "in", "protocol": "udp", "port": "443", "source_ips": ["0.0.0.0/0", "::/0"]},
  {"direction": "in", "protocol": "udp", "port": "41641", "source_ips": ["0.0.0.0/0", "::/0"]},
  {"direction": "in", "protocol": "icmp", "source_ips": ["0.0.0.0/0", "::/0"]}
]
EOF

HCLOUD_TOKEN="$(op read "op://<vault>/<item-id>/credential")" \
  hcloud firewall create --name web-only --rules-file fw-rules.json
HCLOUD_TOKEN="$(op read "op://<vault>/<item-id>/credential")" \
  hcloud firewall apply-to-resource web-only --type server --server runner-1
```

Remove the `80` and `443` rules if the server has no public web service.
Outbound traffic stays open. Tailscale and Cloudflare Tunnel use outbound
connections, so they continue to work. UDP `41641` lets peers make direct
Tailscale connections. Without it, Tailscale uses relays, which are slower.

From your client, test each public port that must be closed:

```bash
nc -z -w 3 203.0.113.10 5432 && echo OPEN || echo closed
```

Then make a new Tailscale SSH connection. Test each public site.

Traffic from a container to the server's own public address does not leave
the server. The provider firewall does not block it. Do not use this path as
an access method. See [Dokploy private services](dokploy-private-services.md).

## netcup

netcup manages its firewall in the Server Control Panel (SCP), under
**Firewall Policies** and the server's **Firewall** tab. It differs from the
Hetzner firewall in two ways:

- It is stateful for TCP only. It does not track UDP. It drops the reply to an
  outbound UDP request unless an incoming rule accepts that reply.
- The implicit rules at the end are **Accept all**. When a policy with your own
  incoming rule is attached and saved, the implicit incoming rule changes to
  **DROP**. The default policies `netcup Mail block` and `netcup Ping allow` do
  not cause this change.

Create one policy for each rule, then attach the policies to the interface and
save. The policy form copies a new rule row from the previous row, so set one
rule for each policy. The server view shows ports as server side, then remote
side. Check each rule in the policy editor, which shows source and destination
ports in separate columns.

| Policy rule | Why |
| --- | --- |
| INGRESS, UDP, destination port `41641`, ACCEPT | Direct Tailscale connections |
| INGRESS, UDP, source port `123`, ACCEPT | NTP replies, so the clock stays correct |
| INGRESS, UDP, source port `53`, ACCEPT | DNS replies for resolvers other than netcup's |

DNS to the netcup resolvers is always allowed. Tailscale MagicDNS forwards to
them, so the host works without the DNS rule. Add the DNS rule before you
install Docker, `cloudflared`, or another tool with its own resolver. QUIC and
HTTP/3 also use UDP: see [Cloudflare Tunnel](#cloudflare-tunnel-not-tested).

Keep `netcup Ping allow`. IPv6 needs ICMPv6 for neighbor discovery and path
MTU. Keep `netcup Mail block` unless you need outbound mail.

UFW on the host is stateful. It still drops unsolicited packets that these
provider rules accept.

`tailscale netcheck` can show `UDP: false` after this change. The command tests
from random local ports, which the firewall drops. Check the real path with
`tailscale ping <server>` from a client: it must show a direct address, not
`DERP`.

See the [netcup firewall documentation](https://www.netcup.com/en/helpcenter/documentation/server/firewall).

## Cloudflare Tunnel (not tested)

This is a plan. Nobody tested it on a server.

With a tunnel, the server accepts no inbound web connections. `cloudflared` opens
outbound connections to Cloudflare, and Cloudflare sends visitors through them.
The provider firewall and UFW can then block ports 80 and 443, and the server IP
address is not in DNS. Use Tailscale for SSH and a tunnel for web traffic.

1. Run the application on `127.0.0.1` only. For Docker, publish the port on loopback (`"127.0.0.1:8080:80"`).
2. Install `cloudflared` from the Cloudflare package source.
3. Create the tunnel and its DNS record with `cloudflared` or the Cloudflare API.
4. Point the tunnel ingress at `http://127.0.0.1:8080`.
5. Run `cloudflared` as a systemd service.
6. Test the public hostname. From outside, check that ports 80 and 443 on the server are closed.

`cloudflared` uses QUIC on UDP port 7844 by default. The netcup firewall drops
the UDP replies. Do one of these:

- Set `protocol: http2` in the `cloudflared` configuration. It then uses TCP.
- Add an SCP policy: INGRESS, UDP, source port `7844`, ACCEPT.

For tunnel origins on a Dokploy server, see [Dokploy private services](dokploy-private-services.md#cloudflare-tunnel-origins).

## Recovery

- Hetzner: remove the firewall from the server with
  `hcloud firewall remove-from-resource web-only --type server --server runner-1`.
- netcup: use the SCP **Screen** tab as the console. Sign in as `root` with the
  password from the welcome email of the provider. Keep that password in your
  password manager. You can change the firewall in SCP without access to the server.
