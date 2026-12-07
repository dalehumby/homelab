# CLAUDE.md

This is a homelab infrastructure repo managing Docker Swarm stacks and Docker Compose services on a 3-node cluster (2x Raspberry Pi 4B + 1x Dell x86 server). All persistent data lives under `/media/cluster/<service>/` — a shared network mount available across nodes.

## Deployment

**Docker Swarm stacks** (multi-node, managed services):
```bash
docker stack deploy -c home-stack.yaml home
docker stack deploy -c proxy-stack.yaml proxy
docker stack deploy -c cron-stack.yaml cron
docker service ls
```

**Docker Compose** (single-host only; used when device passthrough is needed, e.g. USB Zigbee stick):
```bash
docker compose up -d        # uses compose.yaml
```

## Architecture

| File | Purpose |
|------|---------|
| `home-stack.yaml` | IoT/home automation: Mosquitto MQTT, Node-RED, Home Assistant, ESPHome, Homepage, syslog-ng, ConvertX, BentoPDF |
| `proxy-stack.yaml` | Traefik v3 reverse proxy (TLS via Let's Encrypt HTTP challenge), Technitium DNS server (LAN-wide ad/malware blocking) |
| `cron-stack.yaml` | Scheduled jobs via `swarm-cronjob`: dynamic DNS update every 5 min, weekly `docker system prune` |
| `compose.yaml` | Device-dependent services on the Dell host: Zigbee2MQTT, govee2mqtt, iSponsorBlockTV |

Intrusion detection/banning is handled outside this repo by `firewatch` (a separate home-grown service tailing Traefik/Home Assistant/MikroTik logs and banning offending IPs via the MikroTik firewall).

**Secrets**: Swarm stacks use Docker secrets (`external: true`) — never committed. Compose uses `.env` (gitignored). Don't add secrets to YAML files.

**Networking**: Traefik is the ingress for `*.humby.co.za`. Services that need external access join the `proxy_default` network and set `traefik.enable=true` deploy labels. Services that don't need external access set `traefik.enable=false`.

**Traefik TLS**: Uses `mytlschallenge` cert resolver (HTTP-01). HTTP (`web`, port 80) → HTTPS (`websecure`, port 443) redirection is handled by a `catchall-redirect` router in `/media/cluster/traefik/dynamic_conf.yml` (not Traefik's native entrypoint-level redirection — that runs at near-max priority and would override any future router that intentionally needs plain HTTP, e.g. for a TLS-incapable device). Dashboard runs insecurely on port 8080 (internal only).

**Placement**: The Traefik service and `swarm-cronjob` manager are pinned to `node.role==manager`. The prune cron job runs `mode: global` (all nodes).

**DNS (Technitium)**: Also pinned to `node.role==manager`. Publishes port 53 (tcp+udp) in `mode: host` so its client stats/logs show real LAN device IPs (ingress mode SNATs everything to an internal mesh IP — tried Sept 2026, reverted Oct 2026).

Catch: containers on the *same node* cannot reach a host-mode port via the node's LAN IP (`10.0.0.10`) — hairpin NAT fails, DNS times out, and every container on the node (Home Assistant etc.) loses outbound name resolution. Plain `docker run -p` has the same problem. The fix is in `/etc/docker/daemon.json`: `"dns": ["172.18.0.1"]` (the `docker_gwbridge` gateway). Swarm containers (and `network_mode: host` ones) then reach Technitium over a direct host-local route with no NAT. Containers on a *different* bridge can't reach that gateway, so `compose.yaml`'s bridge-networked services set `dns: [172.19.0.1]` (their own bridge gateway, subnet pinned in `compose.yaml`). **Any new bridge-networked service added to `compose.yaml` needs the same `dns` line**, or it will have no outbound DNS; `network_mode: host` services don't. If `docker_gwbridge` is ever recreated with a different subnet, update the daemon.json address.

The manager node also needs `systemd-resolved`'s stub DNS listener disabled, otherwise port 53 is taken (`address already in use`) — and since `systemd-resolved` starts before `docker.service`, that breaks Technitium on every reboot. The manager host's own DNS deliberately uses public resolvers rather than Technitium, so Docker can always re-pull Technitium's image (Oct 2026 outage: a prune deleted it, and the host could no longer resolve the registry). These steps are all in readme.md's "Manager node extra setup".

## MikroTik

The homelab uses MikroTik routers. Before working on anything MikroTik-related (RouterOS config, firewall rules, scripts, the API, or the `firewatch` integration), fetch https://manual.mikrotik.com/llms.txt — MikroTik's agent-oriented documentation index — and follow its links to the relevant pages, rather than relying on memory.

## Homepage

When adding or removing a service, also update `/media/cluster/homepage/services.yaml` to keep the dashboard in sync. Add entries under the appropriate section with `icon`, `href`, and `description`.

## Linting

```bash
yamllint .
```

Config is in `.yamllint`: 2-space indentation, max line length 200, document-start disabled, truthy allows `true/false/on/off`.
