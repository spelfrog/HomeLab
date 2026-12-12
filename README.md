# HomeLab

Collection of configuration files

## Containers

Belongs in /etc/containers/systemd/

### gluetun

If the wireguard kernel module is not loaded:
```bash
sudo -i

echo "wireguard" > /etc/modules-load.d/wireguard.conf
```


```bash
sudo mkdir -p /var/config/gluetun

```bash
printf "*****************" | sudo podman secret create wireguard_private_key -
printf "*****************" | sudo podman secret create wireguard_preshared_key -
printf "12.34.56.78/32" | sudo podman secret create wireguard_addresses -
```

#### Speed test
```bash
sudo podman run --network container:gluetun --rm python bash -c "curl -s https://raw.githubusercontent.com/sivel/speedtest-cli/master/speedtest.py | python -"
```

### lego

Obtains one Let's Encrypt wildcard certificate for `reihungen.de` and `lügen.eu`
via the DNS-01 challenge on INWX. `xn--lgen-0ra.eu` is the punycode form of
`lügen.eu`; lego does not convert IDNs itself.

```bash
sudo mkdir -p /var/config/lego

printf "inwx-user" | sudo podman secret create inwx_username -
printf "inwx-pass" | sudo podman secret create inwx_password -
```

Optional: test the INWX credentials against the staging CA first. This uses a
separate data directory, so nothing needs to be cleaned up afterwards:

```bash
sudo podman run --rm -it \
  --secret inwx_username,type=env,target=INWX_USERNAME \
  --secret inwx_password,type=env,target=INWX_PASSWORD \
  -v /var/config/lego-staging:/.lego:Z \
  docker.io/goacme/lego:latest \
  run --server letsencrypt-staging \
  --accept-tos --email raphael.grund@gmail.com --path /.lego --dns inwx \
  --domains reihungen.de --domains '*.reihungen.de' \
  --domains xn--lgen-0ra.eu --domains '*.xn--lgen-0ra.eu'
sudo rm -rf /var/config/lego-staging
```

lego runs on **both** hosts (core1 and core2), each with its own copy of the
secrets and its own certificate. `lego run` obtains the certificate on the
first run and renews it on later runs when due, so the first real issuance is
simply:

```bash
sudo systemctl start lego.service && journalctl -u lego
```

The files land in `/var/config/lego/certificates/reihungen.de.{crt,key,issuer.crt,json}`.
Consumers mount that directory read-only. Renewal runs from `lego.timer` (see System).

To add another domain, append it as `--domains` in `lego.container`, add
`--renew-force` once, start the service, then remove the flag again.

### adguard

AdGuard Home lives in `containers/adguard/`. It is the DNS server for the home
network on `192.168.2.13:53`, forwards to Quad9 over DoT and blocks with
OISD big plus HaGeZi Threat Intelligence Feeds (about 2.3 million rules, allow
300 to 400 MB RAM).

`AdGuardHome.yaml` is the whole configuration. Shipping it skips the first-run
wizard. The web password is a bcrypt hash in that file, not a podman secret;
the repo copy holds a placeholder, the real hash goes into the deployed file only:

```bash
sudo mkdir -p /var/config/adguard /var/lib/adguard
sudo cp AdGuardHome.yaml /var/config/adguard/AdGuardHome.yaml
sudo podman exec caddy caddy hash-password          # paste the password, copy the $2a$... hash
sudo sed -i 's|\$2a\$14\$REPLACE_WITH_BCRYPT_HASH|<hash>|' /var/config/adguard/AdGuardHome.yaml
sudo systemctl restart adguard
```

AdGuard fills in every key missing from the file with its default and rewrites
it on start. Diff `/var/config/adguard/AdGuardHome.yaml` against the repo copy
after the first boot and after any change made in the UI.

The local A records for all `*.reihungen.de` hostnames are `filtering.rewrites`
in `AdGuardHome.yaml`, so they resolve to core1/core2 inside the home network
instead of the public wildcard. A rewrite with only an A answer makes AAAA
queries return an empty NOERROR instead of the public wildcard CNAME, no
dnsmasq workaround needed. Check with
`dig @192.168.2.13 AAAA jellyfin.reihungen.de` (NOERROR, no answer section).

Clients that cached the public answer need a flush, e.g. `resolvectl flush-caches`.

IPv6 clients learn their DNS server from the router (RDNSS / DHCPv6), so core1
needs a stable IPv6 address for AdGuard to listen on. The SLAAC addresses are
dynamic; a fixed ULA is added to the NetworkManager profile (persistent, also
on CoreOS) and published in `adguard.container`:

```bash
sudo nmcli con mod enp1s0 +ipv6.addresses fd39:1295:99cc::13/64
sudo nmcli con up enp1s0
```

In the router, announce `fd39:1295:99cc::13` as DNSv6 server (RDNSS and
DHCPv6) and `192.168.2.13` as DHCPv4 DNS server.

The container runs on the host network (the podman bridge is IPv4-only, an
IPv6 host port cannot be forwarded into it). `dns.bind_hosts` therefore lists
`192.168.2.13` and the ULA explicitly, `http.address` is `127.0.0.1:8888` and
reached through caddy as `adguard.reihungen.de`.

Replaced pihole in October 2026. The pihole data is still in
`/var/lib/pihole/` and `/var/lib/pihole-backup-v5-*.tar.gz` on core1 until
AdGuard has proven itself; `adguard.container` has `Conflicts=pihole.service`
so both never bind port 53 at once.

### paperless (paperless-ngx + postgres + redis)

Paperless-ngx, its PostgreSQL, Redis and the `paperless.network` live in
`containers/paperless/`. The database is only reachable inside
`paperless.network`, so its credentials are kept inline. Two values are
placeholders in `paperless.container` and stay out of the repo: the Django
secret key, and `PAPERLESS_IGNORE_DATES`, a comma separated list of personal
dates (birthdays and the like) that OCR must not pick as the document date.
Patch them into the deployed copy only:

```bash
sudo cp paperless.container /etc/containers/systemd/paperless/paperless.container
sudo sed -i "s|REPLACE_WITH_SECRET_KEY|$(openssl rand -base64 64 | tr -d '\n')|; s|dd.mm.yyyy|<dates>|" \
  /etc/containers/systemd/paperless/paperless.container
sudo systemctl daemon-reload && sudo systemctl restart paperless
```

Changing the secret key logs every user out, keep the deployed value when
only the dates change.

The web UI is published on port `8000` and reached through caddy as
`paperless.reihungen.de`.

### immich (server + machine learning + postgres + valkey)

Immich's four containers and the `immich.network` live in `containers/immich/`.
The database is only reachable inside `immich.network`, so its credentials are
kept inline.

Replaced PhotoPrism in December 2026. The PhotoPrism units are kept in
`containers/inactive/photo/`; its originals, phone uploads, sidecar files and a
database dump are on rockrack in `/mnt/btrfs/backup/photoprism/`.

```bash
sudo mkdir -p /var/data/immich/library /var/data/immich/postgres /etc/containers/systemd/immich
sudo cp immich* /etc/containers/systemd/immich/
sudo systemctl daemon-reload
sudo systemctl start immich-server    # brings up postgres, valkey and machine learning too
```

The web UI is published on `127.0.0.1:2283` only and reached through caddy as
`immich.reihungen.de`; scripts and the mobile app use that name too, not the port.
The first user who registers there becomes the admin.
Hardware transcoding is off until it is selected in the admin page under
*Video transcoding settings*; `/dev/dri/renderD128` is already passed in.

Updates come from `podman-auto-update.timer`, the image tags decide what it may
pull: `v3` follows every Immich 3.x release, `valkey:9` every 9.x release, the
postgres tag is fixed and only gets rebuilds. A new Immich major version is a
manual change of the tag in `immich-server.container` and
`immich-machine-learning.container`, after reading its release notes.

The server and machine learning have memory limits (`Memory=` in their units),
because core1 has 7.7 GB and no swap. If one of them restarts during a large
import, `journalctl -k | grep -i oom` shows whether the limit was the cause.

### homeassistant (home assistant + otbr)

`otbr` is the OpenThread Border Router for the Thread radio (SkyConnect / ZBT-1
with RCP firmware). Both containers use the host network; homeassistant talks
to otbr's REST API on `127.0.0.1:8081`.

```bash
sudo mkdir -p /var/config/homeassistant /var/lib/otbr

# find the radio and put its path into AddDevice= in otbr.container
ls -l /dev/serial/by-id/

# otbr routes between Thread and the LAN, it needs IPv6 forwarding on the host
printf "net.ipv6.conf.all.forwarding = 1\n" | sudo tee /etc/sysctl.d/90-otbr.conf
sudo sysctl --system
# forwarding must not cost core1 its RA default route, check it is still there
ip -6 route show default
```

Then in Home Assistant: Settings → Devices & Services → Add *Open Thread Border
Router* with URL `http://127.0.0.1:8081`, then add *Thread*.

`matter-server` (matter.js) is the Matter controller, homeassistant connects to
it on `ws://127.0.0.1:5580/ws`. It runs as uid 1000:

```bash
sudo mkdir -p /var/config/matter-server && sudo chown 1000:1000 /var/config/matter-server
```

In Home Assistant add the *Matter* integration with `ws://127.0.0.1:5580/ws`.
Devices are commissioned from the Home Assistant Companion app (Settings →
Devices & Services → Add device → Add Matter device). For Thread devices the
phone needs the Thread credentials first: Android: Companion app → Settings →
Troubleshooting → Sync Thread credentials, iOS: Thread integration → Configure →
Send credentials to phone.

`victoriametrics` stores Home Assistant's states long term, the retention is 7
years (`-retentionPeriod=7y` in `victoriametrics.container`). It runs as uid
1000 and has no login, so it only listens on loopback:

```bash
sudo mkdir -p /var/data/victoriametrics && sudo chown 1000:1000 /var/data/victoriametrics
```

In Home Assistant add the *InfluxDB* integration (Settings → Devices & Services)
with version 1.x, URL `http://127.0.0.1:8428`, database `home_assistant`, user
and password empty. The connection can only be set in the UI; entity filters
are optional YAML under `influxdb:`. VictoriaMetrics speaks the InfluxDB write
protocol and names each series `<measurement>_<field>`.

It also collects the host and container metrics of core1 and core2 (see
[monitoring](#monitoring-node-exporter--podman-exporter--smartctl-exporter)). Its configuration
lives in `homeassistant/victoriametrics/` and is mounted read-only:

```bash
cd containers/homeassistant
sudo mkdir -p /var/config/victoriametrics
sudo cp -r victoriametrics/scrape.yml victoriametrics/dashboards /var/config/victoriametrics/
```

| File                    | Purpose                                                        | After a change                                         |
|-------------------------|----------------------------------------------------------------|--------------------------------------------------------|
| `scrape.yml`            | exporters to scrape every 30 s, each with a `host` label       | copy, then `curl -X POST http://127.0.0.1:8428/-/reload` |
| `dashboards/hosts.json` | "Hosts and containers" page in the vmui *Dashboards* tab       | copy, then reload the browser page                     |

The query UI and the dashboards are at <https://metrics.reihungen.de>. The
Caddy site passes on only the read requests that vmui makes; writing,
importing, deleting and the admin API answer 403 there. For those use an ssh
tunnel: `ssh -L 8428:127.0.0.1:8428 core@192.168.2.13`, then
`http://localhost:8428`.

#### Server page in Home Assistant

`homeassistant/config/` holds the two files behind the *Server* dashboard
(CPU, memory, disk, CPU temperature and running containers per host). Home
Assistant's own configuration is not in this repo, it lives in
`/var/config/homeassistant` on core1.

- `rest_hosts.yaml`: `rest` sensors that query VictoriaMetrics once a minute
  (`sensor.core1_cpu_usage`, `sensor.core2_disk_usage_media`, ...), and the
  sensors behind the server alerts below. It is
  deployed as a block at the end of `/var/config/homeassistant/rest.yaml`,
  between the `BEGIN host metrics` and `END host metrics` lines: replace that
  block, then run the action `rest.reload` (Developer tools → YAML → RESTful
  entities). The rest integration ignores a second `rest xyz:` block, so the
  sensors cannot be a separate include.
- `dashboards/server.yaml`: copy to `/var/config/homeassistant/dashboards/`.
  It is registered in `configuration.yaml` under `lovelace: dashboards:` as
  `server-status` (`mode: yaml`, `filename: dashboards/server.yaml`); a new
  entry there needs a Home Assistant restart, a changed file only a page
  reload.

#### Server alerts by Telegram

Six automations (`homeassistant/config/automations_server.yaml`, names start
with *Server:*) send a Telegram message to `notify.raphael` through the bot that
is already set up in Home Assistant:

| Alert | Condition |
| --- | --- |
| Festplatte fast voll | `/var` of a host or a disk below `/var/mnt` above 90 % for 5 minutes |
| SMART-Problem | a disk fails its SMART health check or has bad sectors (attributes 5, 197, 198) |
| CPU zu heiß | CPU temperature above 85 °C for 10 minutes |
| Host meldet keine Daten | an exporter of core1 or core2 cannot be scraped for 5 minutes |
| Container läuft nicht | a container that ran for more than 1 of the last 24 hours is gone for 5 minutes |
| SMART-Messung der USB-Platten fehlt | the weekly reading is older than 9 days or failed |

Each alert watches one text sensor from `rest_hosts.yaml`
(`sensor.server_alert_disk_space`, ...) that is `ok` or lists what is wrong.
There is one message when a problem starts or its list changes and one when it
is over. While a sensor is unavailable nothing is sent; after a restart of Home
Assistant or VictoriaMetrics a problem that still exists is reported once more.

Limits: if core1 is down nothing can alert, because Home Assistant and
VictoriaMetrics run there. A container that was removed on purpose is reported
for one day. The SMART values of the USB disks are a week old at most.

Deploy: replace the block between `BEGIN server alerts` and `END server alerts`
at the end of `/var/config/homeassistant/automations.yaml` (and the sensor
block in `rest.yaml`), then run the actions `rest.reload` and
`automation.reload`. No restart is needed.

### monitoring (node exporter + podman exporter + smartctl exporter)

Three exporters, the same units on core1 and core2. VictoriaMetrics on core1
scrapes them (`homeassistant/victoriametrics/scrape.yml`).

| Unit                | Port | Delivers                                                             |
|---------------------|------|----------------------------------------------------------------------|
| `node-exporter`     | 9100 | CPU, memory, file systems, disk I/O, network, temperatures           |
| `podman-exporter`   | 9882 | CPU, memory, network and disk per container, with the container name |
| `smartctl-exporter` | 9633 | SMART data of the internal SSD `/dev/sda`: health, temperature, wear |

```bash
cd containers
sudo mkdir -p /etc/containers/systemd/monitoring
sudo cp monitoring/*.container /etc/containers/systemd/monitoring/
# the podman exporter reads the root podman socket
sudo systemctl enable --now podman.socket
sudo systemctl daemon-reload
sudo systemctl start node-exporter podman-exporter smartctl-exporter
```

The ports are open on the LAN without a login, so that core1 can reach
core2's exporters. They are read-only. The podman exporter only sees root
containers, not the rootless ones on core2 (luegen).

The smartctl exporter runs as root with only the `SYS_RAWIO` capability and only
`/dev/sda` passed in, and it does not scan for other disks. The USB disks of
core2 must not be polled: their USB bridge spins the disk up for any SMART
query, even the "are you asleep" check, so polling would end their sleep. They
get one planned reading per week instead, see
[usb-smart-read](#usb-smart-read-core2). It reaches VictoriaMetrics through
node-exporter's textfile collector, which serves every `*.prom` file in
`/var/lib/node-exporter/textfile` (create the directory on every host:
`sudo mkdir -p /var/lib/node-exporter/textfile`).

A new host needs the three units and three more targets in `scrape.yml`.

### caddy

Reverse proxy with the lego certificate, one instance per host. The unit is
identical on both hosts; only the Caddyfile and the hub links differ. Uses host
networking and proxies to the ports the services publish on localhost.

`site/` is a small static hub page served as `core1.reihungen.de` /
`core2.reihungen.de`: `index.html` (shared), `links.<host>.js` (the list of
services, deployed as `links.js`) and `icons/` (SVG logos, see
`icons/README.md`).

First deploy (example core1, use `core2` files on core2):

```bash
sudo mkdir -p /var/config/caddy/site /etc/containers/systemd/caddy
sudo cp Caddyfile.core1 /var/config/caddy/Caddyfile
sudo cp -r site/index.html site/icons /var/config/caddy/site/
sudo cp site/links.core1.js /var/config/caddy/site/links.js
sudo cp caddy.container /etc/containers/systemd/caddy/
sudo cp ../../system/caddy-reload.* /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl start caddy.service
sudo systemctl enable --now caddy-reload.path
```

Use `cp`, not `mv` from `/tmp`: a moved file keeps its `user_tmp_t` SELinux
label and caddy answers 403.

What needs what after a change:

| Changed file          | Action                                                        |
|-----------------------|---------------------------------------------------------------|
| `Caddyfile.<host>`    | copy, then `sudo systemctl start caddy-reload.service`        |
| `site/*`              | copy only, served live                                        |
| `caddy.container`     | copy, `daemon-reload`, `systemctl restart caddy.service`      |
| lego certificate      | nothing, `caddy-reload.path` reloads caddy automatically      |

Adding a service:

1. `Caddyfile.<host>`: new site block with `import cert` and `reverse_proxy`
2. `../adguard/AdGuardHome.yaml`: new `filtering.rewrites` entry
   `domain: name.reihungen.de`, `answer: 192.168.2.1x` (see adguard)
3. `site/links.<host>.js`: new entry, optional logo in `site/icons/`

| Host  | Hostnames (`*.reihungen.de`)                                  |
|-------|---------------------------------------------------------------|
| core1 | core1 (hub), home, paperless, immich, adguard, spoolman, metrics |
| core2 | core2 (hub), jellyfin, jellyseerr, radarr, sonarr, prowlarr, sabnzbd, www.lügen.eu |

### luegen (www.lügen.eu)

Runs on core2 as a **rootless** container under its own system user `luegen`,
isolated from the root podman containers. The image comes from the `luegen.eu`
repo, data is one SQLite file. Hostnames are the punycode form
`xn--lgen-0ra.eu`; the lego certificate already covers them.

www.lügen.eu is the only site block in `Caddyfile.core2` without
`import lan_only`, so it is the only one reachable from the internet.

```bash
# user with subuid range and lingering user session
sudo useradd --create-home --comment "lügen.eu" luegen
sudo loginctl enable-linger luegen
sudo mkdir -p ~luegen/.config/containers/systemd ~luegen/data
sudo cp luegen.container ~luegen/.config/containers/systemd/
# Lies.sqlite from the old host (rockrack: /home/raphael/lugen/Lies.sqlite)
sudo cp Lies.sqlite ~luegen/data/
sudo chown -R luegen:luegen ~luegen

# everything below runs as the luegen user
sudo -u luegen bash -c 'export XDG_RUNTIME_DIR=/run/user/$(id -u)
printf "123456:bot-token-from-botfather" | podman secret create luegen_bot_token -
python3 -c "import secrets;print(secrets.token_urlsafe(32), end=\"\")" | podman secret create luegen_webhook_token -
systemctl --user daemon-reload && systemctl --user start luegen.service
podman exec luegen python -m app.set_webhook'
```

Then copy `caddy/Caddyfile.core2` and `sudo systemctl start caddy-reload.service`.

Updates: `sudo -u luegen XDG_RUNTIME_DIR=/run/user/$(id -u luegen) podman auto-update`.
Unknown Telegram users get their id in the bot reply; add it to `ADMIN_IDS`
in `luegen.container` to grant access.

### jellyfin prowlarr radarr sabnzbd sonarr

```bash
sudo mkdir -p /var/config/
cd /var/config/
sudo mkdir -p jellyfin prowlarr radarr sabnzbd sonarr
sudo chown 1000:1000 sonarr sabnzbd radarr prowlarr jellyfin
```

### sabnzbd

```bash
mkdir /var/mnt/media/.incomplete_downloads
mkdir /var/mnt/media/Downloads
```

## System

Belongs in /etc/systemd/system/

### var-mnt-media

```bash
sudo chown 1000:1000 /var/mnt/media/
```

### lego.timer and caddy-reload.path

```bash
sudo systemctl enable --now lego.timer
sudo systemctl enable --now caddy-reload.path
```

### usb-smart-read (core2)

Reads the SMART data of the USB hard disks once a week, Sunday 12:00
Europe/Berlin (`Persistent=true`: a missed run is caught up after boot). Not
more often, because every reading wakes the disks. The script finds the disks
by transport (usb, rotational), runs `smartctl` from the smartctl-exporter
image and writes `/var/lib/node-exporter/textfile/usb_smart.prom` with the
metric names of the smartctl exporter. If a disk cannot be read, its previous
values stay and `usb_smart_last_read_success` is 0.

```bash
sudo cp usb-smart-read /usr/local/bin/ && sudo chmod 755 /usr/local/bin/usb-smart-read
sudo restorecon /usr/local/bin/usb-smart-read
sudo cp usb-smart-read.service usb-smart-read.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now usb-smart-read.timer
# reading by hand, wakes the disks
sudo systemctl start usb-smart-read.service
```

## Storage

### Add hdd

Add  the drive to the file system
```bash
# create physical volume
sudo pvcreate /dev/sd?
# add to volume group
sudo vgextend external /dev/sdc
# extend logical volume
sudo lvm lvextend -l +100%FREE /dev/mapper/external-media
# resize fs
sudo resize2fs /dev/mapper/external-media 
```

~The up spin down. Use a toolbox for hdparm~
```bash
sudo toolbox enter
dnf install hdparm -y
```






