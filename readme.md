# Homelab Provisioning
Use Docker Swarm (and less ideally, Docker Compose) to manage deployments. 

## Steps to perform when installing a new server
- On a clean Ubuntu server
- `apt update`
- `apt upgrade`
- Setup SSH keys (if going to commit)
- `git clone https://github.com/dalehumby/homelab.git`
- `cd homelab`

### Manager node extra setup
Whichever node is `node.role==manager` (currently the Dell x86, `homedell`) runs Traefik and Technitium DNS (`proxy-stack.yaml`), and swarm-cronjob (`cron-stack.yaml`).

Technitium needs port 53 free for Docker's swarm routing mesh to bind. Ubuntu's `systemd-resolved` binds its own stub DNS listener to that port by default, so it must be disabled — otherwise Technitium fails to start with "address already in use" on every boot, since `systemd-resolved` always starts before `docker`:
```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
sudo tee /etc/systemd/resolved.conf.d/no-stub.conf <<'EOF'
[Resolve]
DNSStubListener=no
EOF
sudo systemctl restart systemd-resolved
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
```
The last line repoints `/etc/resolv.conf` at systemd-resolved's non-stub file instead of the (now disabled) `127.0.0.53` stub.

Technitium publishes port 53 in `mode: host` (to see real client IPs), which containers on the same node can't reach via the node's LAN IP (hairpin NAT fails). Point Docker's embedded DNS at the `docker_gwbridge` gateway instead (check it with `docker network inspect docker_gwbridge`), then restart Docker and redeploy all stacks + compose so containers pick it up:
```bash
# merge into existing /etc/docker/daemon.json
"dns": ["172.18.0.1"]
sudo systemctl restart docker
```

The host's own DNS must **not** be Technitium. Otherwise, if Technitium's image is ever missing, Docker can't resolve the registry to re-pull it, and the host can't recover by itself. In `/etc/netplan/00-installer-config.yaml`, ignore the DHCP-provided DNS (which is Technitium) and use public resolvers, then `sudo netplan apply`:
```yaml
network:
  ethernets:
    enp0s31f6:
      dhcp4: true
      dhcp4-overrides:
        use-dns: false
      nameservers:
        addresses: [1.1.1.1, 9.9.9.9]
  version: 2
```

## Directory layout
Containers assume that all files are available on a mount `/media/cluster`. Each service has its own sub-directory in the cluster directory. (TODO describe network mount / glusterfs)

## Docker Swarm
I am running 2x [Raspberry Pi 4B](https:///www.raspberrypi.org/products/raspberry-pi-4-model-b/) with 4 GB RAM and 32 GB Micro SD card in [Docker Swarm mode](https://docs.docker.com/engine/swarm/), and a Dell x86 server with 24 GB RAM. 

There are several Stacks that define various services:
- [`home-stack.yaml`](home-stack.yaml): IoT and home automation services
- [`proxy-stack.yaml`](proxy-stack.yaml): Run Traefik proxy server, including SSL termination, so can access services from the internet
- [`cron-stack.yaml`](cron-stack.yaml): Launch periodic jobs like updating dynamic DNS and removing old containers

### Deploy a stack
For example, the IoT "home" services: `docker stack deploy -c home-stack.yaml home`

This creates a `home_default` network and each service is prefixed with `home_` eg `home_homeassistant`.

`docker service ls` to see which services are running.

Use [secrets](https://docs.docker.com/engine/swarm/secrets/) and [configs](https://docs.docker.com/engine/swarm/configs/) so I don't have to commit sensitive info to repo.

## Docker Compose
Swarm cannot pass through devices (like Zigbee USB or USB SDR dongles), and anyway the container needs to run on the host where the device is.

- `compose.yaml`: Containers that run on the primary host (Dell)

To deploy the services: `docker compose up -d`

Using .env for secrets, not commmited to repo.
