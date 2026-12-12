# HomeLab

Configuration of two Fedora CoreOS hosts at home. Every service is a podman
container that systemd starts from a Quadlet unit.

| Host  | Address        | Runs                                                                    |
|-------|----------------|-------------------------------------------------------------------------|
| core1 | `192.168.2.13` | adguard (DNS), homeassistant, victoriametrics, immich, paperless, spoolman |
| core2 | `192.168.2.14` | gluetun, jellyfin and the media tools, luegen, the USB media disks      |
| both  |                | caddy, lego, monitoring                                                 |

Where the files of this repo go on a host:

| In the repo                         | On the host                                         | After a change                                        |
|-------------------------------------|-----------------------------------------------------|-------------------------------------------------------|
| `containers/` units (`.container`, `.network`) | `/etc/containers/systemd/`, subfolders allowed | `sudo systemctl daemon-reload`, then restart the service |
| `system/` units and scripts         | `/etc/systemd/system/`, scripts `/usr/local/bin/`   | `sudo systemctl daemon-reload`                        |
| configuration files next to a unit  | `/var/config/<service>/`                            | see the section of the service                        |

Copy files with `cp`, not `mv`: a moved file keeps the SELinux label of where it
came from and the container cannot read it. Images with `AutoUpdate=registry`
are updated by `podman-auto-update.timer`. `containers/inactive/` holds units
that are no longer deployed.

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
network on `192.168.2.13:53`, forwards to Quad9 and Cloudflare over DoT and blocks with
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

The history of Home Assistant is kept for 7 years in
[victoriametrics](#victoriametrics), which is its own section below.

#### Server page and alerts

`homeassistant/config/` holds what Home Assistant needs to show and watch core1
and core2. Home Assistant's own configuration is not in this repo, it lives in
`/var/config/homeassistant` on core1. The three files keep their path below
that directory and are always copied whole:

| File below `homeassistant/config/`                | Purpose                                             | After a change                                 |
|---------------------------------------------------|-----------------------------------------------------|------------------------------------------------|
| `packages/server_monitoring.yaml`                 | the sensors, the alert sensors and the six alerts   | actions `rest.reload` and `automation.reload`  |
| `blueprints/automation/homelab/server_alert.yaml` | when an alert sends which message                   | action `automation.reload`                     |
| `dashboards/server.yaml`                          | the *Server* dashboard                              | reload the browser page                        |

The actions are under Developer tools → Actions. `configuration.yaml` needs two
entries once:

```yaml
homeassistant:
  packages: !include_dir_named packages

lovelace:
  dashboards:
    server-status:
      mode: yaml
      title: Server
      icon: mdi:server
      show_in_sidebar: true
      filename: dashboards/server.yaml
```

The `packages` line takes effect with the two reload actions. A new dashboard
entry needs a restart of Home Assistant.

All sensors are `rest` sensors that ask VictoriaMetrics once a minute. The
dashboard sensors (`sensor.core1_cpu_usage`, ...) are one number each. An alert
sensor (`sensor.server_alert_*`) is the number of problems, and its attribute
`result` lists them. The thresholds are in the queries of the package file and
nowhere else; the gauges of the dashboard turn red at the same values.

| Alert (names start with *Server:*)  | Reports                                                                                   |
|-------------------------------------|-------------------------------------------------------------------------------------------|
| Host meldet keine Daten             | an exporter of core1 or core2 cannot be scraped                                           |
| Festplatte fast voll                | `/var` or anything mounted below `/var/mnt` is over 90 % full, or the media volume of core2 is not mounted |
| CPU zu heiß                         | CPU temperature above 85 °C, here for 10 minutes                                          |
| SMART-Problem                       | a disk fails its SMART health check or has bad sectors (attributes 5, 197, 198)           |
| Dienst fehlgeschlagen               | a systemd service is `failed` or was restarted more than 3 times in 15 minutes; every container is a service |
| SMART-Messung der USB-Platten fehlt | the last good weekly reading of a USB disk is older than 9 days                           |

The messages go to `notify.raphael` through the Telegram bot that is already set
up in Home Assistant. Every alert works the same way:

1. A problem that lasts 5 minutes sends one message with the list of what is wrong.
2. A list that changes and stays changed for 5 minutes sends one more.
3. When the sensor was back at 0 for 10 minutes, the all-clear is sent. There is
   never an all-clear without a message before it.

What does not send anything:

- A sensor without an answer from VictoriaMetrics. That is neither a problem nor solved.
- An all-clear while *Host meldet keine Daten* is active. The problems of a host
  that delivers no data are missing from the answers, not solved.

Every 15 minutes each alert also checks for a problem that nobody was told
about. That is the case after a restart of Home Assistant, after a reload of a
changed alert, and after switching an alert off and on: a problem that still
exists is then reported once more, and an all-clear that would have been due in
between is not sent.

Limits: if core1 is down nothing can alert, because Home Assistant and
VictoriaMetrics run there. A service that was stopped by hand is not reported.
A failed service stays in the list until it runs again or
`sudo systemctl reset-failed <name>` clears it. The rootless luegen container on
core2 is not watched. The SMART values of the USB disks are up to a week old;
which disk `sdb` or `sdc` is shows `lsblk -o NAME,SERIAL` on core2.

### victoriametrics

Runs on core1 and stores two things, both for 7 years (`-retentionPeriod=7y` in
the unit): the history of Home Assistant, and the host and container metrics of
core1 and core2, which it collects itself from the exporters in
[monitoring](#monitoring). It runs as uid 1000.

The repo folder is `containers/victoriametrics/`. On core1 the unit lives in
`/etc/containers/systemd/homeassistant/`, where it was first deployed; the
folder below `/etc/containers/systemd/` has no meaning to systemd.

```bash
cd containers/victoriametrics
sudo mkdir -p /var/data/victoriametrics /var/config/victoriametrics
sudo chown 1000:1000 /var/data/victoriametrics
sudo cp -r scrape.yml dashboards /var/config/victoriametrics/
sudo cp victoriametrics.container /etc/containers/systemd/homeassistant/
sudo systemctl daemon-reload && sudo systemctl start victoriametrics
```

| File                    | Purpose                                                   | After a change                            |
|-------------------------|-----------------------------------------------------------|-------------------------------------------|
| `scrape.yml`            | exporters to scrape every 30 s, each with a `host` label  | copy, check, reload (commands below)      |
| `dashboards/hosts.json` | "Hosts and containers" page in the vmui *Dashboards* tab  | copy, then reload the browser page        |

```bash
sudo cp scrape.yml /var/config/victoriametrics/
# reads the copied file and says "-promscrape.config is ok", or what is wrong with it
sudo podman exec victoriametrics /victoria-metrics-prod \
  -promscrape.config=/etc/victoriametrics/scrape.yml -promscrape.config.dryRun
curl -X POST http://127.0.0.1:8428/-/reload
```

Home Assistant writes to it with the *InfluxDB* integration (Settings → Devices
& Services): version 1.x, URL `http://127.0.0.1:8428`, database
`home_assistant`, user and password empty. The connection can only be set in
the UI; entity filters are optional YAML under `influxdb:`. VictoriaMetrics
speaks the InfluxDB write protocol and names each series `<measurement>_<field>`.

VictoriaMetrics has no login, so it listens on `127.0.0.1:8428` only. The query
UI and the dashboards are at <https://metrics.reihungen.de>: the Caddy site
passes on just the read requests that the UI makes. Writing, importing,
exporting, deleting and the admin API answer 403 there, and other web sites
cannot read through a browser. For everything else use an ssh tunnel:
`ssh -L 8428:127.0.0.1:8428 core@192.168.2.13`, then `http://localhost:8428`.

### monitoring

Three exporters, the same units on core1 and core2. VictoriaMetrics on core1
scrapes them (`victoriametrics/scrape.yml`).

| Unit                | Port | Delivers                                                                        |
|---------------------|------|---------------------------------------------------------------------------------|
| `node-exporter`     | 9100 | CPU, memory, file systems, disk I/O, network, temperatures, failed and restarting systemd services, and every `*.prom` file in `/var/lib/node-exporter/textfile` |
| `podman-exporter`   | 9882 | CPU, memory, network and disk per container, with the container name            |
| `smartctl-exporter` | 9633 | SMART data of the internal SSD: health, temperature, wear                       |

Setup on a host, here core2:

```bash
cd containers/monitoring
sudo mkdir -p /etc/containers/systemd/monitoring/smartctl-exporter.container.d
sudo mkdir -p /var/lib/node-exporter/textfile
sudo cp *.container /etc/containers/systemd/monitoring/
# tells the smartctl exporter which disk is the internal SSD of this host
sudo cp smartctl-exporter.core2.conf /etc/containers/systemd/monitoring/smartctl-exporter.container.d/disk.conf
# the podman exporter reads the root podman socket
sudo systemctl enable --now podman.socket
sudo systemctl daemon-reload
sudo systemctl start node-exporter podman-exporter smartctl-exporter
```

The ports are open on the LAN without a login, so that core1 can reach
core2's exporters. They are read-only. The podman exporter only sees root
containers, not the rootless ones on core2 (luegen).

The smartctl exporter runs as root with only the `SYS_RAWIO` capability and gets
exactly one disk: the SSD, named by its `/dev/disk/by-id/` link in
`smartctl-exporter.<host>.conf`. Not `/dev/sda`, because the kernel hands out
`sda`, `sdb`, `sdc` in the order the disks answer at boot. The USB disks of
core2 must never be polled: their USB bridge spins the disk up for any SMART
query, even the "are you asleep" check, so polling would end their sleep. They
get one planned reading per week instead, see [usb-smart-read](#usb-smart-read).

A new host needs:

1. the setup above with its own `smartctl-exporter.<host>.conf`
   (`ls -l /dev/disk/by-id/ | grep ata-` shows the name of the SSD)
2. three more targets in `victoriametrics/scrape.yml`
3. its sensors in `homeassistant/config/packages/server_monitoring.yaml` and its
   gauges in `dashboards/server.yaml`; the alerts cover it without a change
4. [usb-smart-read](#usb-smart-read), if it has USB hard disks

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
   `domain: name.reihungen.de`, `answer: 192.168.2.1x` (see adguard). The
   deployed file has the real password hash, so add the same entry there by
   hand instead of copying the file: `sudo systemctl stop adguard`, edit
   `/var/config/adguard/AdGuardHome.yaml`, `sudo systemctl start adguard`
3. `site/links.<host>.js`: new entry, optional logo in `site/icons/`
4. the hostname table below
5. copy the Caddyfile and `links.js` as in the table above, then
   `sudo systemctl start caddy-reload.service`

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

### lego.timer

Renews the certificate, see lego. `caddy-reload.path` belongs to it and is
enabled in the caddy section.

```bash
sudo systemctl enable --now lego.timer
```

### usb-smart-read

Only on core2. Reads the SMART data of the USB hard disks once a week, Sunday
12:00 Europe/Berlin (`Persistent=true`: a missed run is caught up after boot).
Not more often, because every reading wakes the disks. The script finds the
disks by transport (usb, rotational), so a new disk is included without a
change. It runs `smartctl` from the smartctl-exporter image and writes one file
per disk, `/var/lib/node-exporter/textfile/usb_smart_<serial>.prom`, with the
metric names of the smartctl exporter.

A disk that cannot be read keeps the file of its last good reading. Home
Assistant alerts when that reading is older than 9 days, and a few minutes
after a run that ended as failed. After a disk was removed for good, delete its file.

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
