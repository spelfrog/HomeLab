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

- Copy files with `cp`, not `mv`. A moved file keeps the SELinux label of where
  it came from and the container cannot read it (caddy answers 403).
- Images with `AutoUpdate=registry` are updated by `podman-auto-update.timer`.
- `containers/inactive/` holds units that are no longer deployed.
- Why a unit is built the way it is stands in the comments of the unit.

## Containers

### gluetun

VPN container on core2, the download tools use its network.

Load the wireguard kernel module, if it is missing:

```bash
sudo -i

echo "wireguard" > /etc/modules-load.d/wireguard.conf
```

Secrets:

```bash
sudo mkdir -p /var/config/gluetun

printf "*****************" | sudo podman secret create wireguard_private_key -
printf "*****************" | sudo podman secret create wireguard_preshared_key -
printf "12.34.56.78/32" | sudo podman secret create wireguard_addresses -
```

Speed test:

```bash
sudo podman run --network container:gluetun --rm python bash -c "curl -s https://raw.githubusercontent.com/sivel/speedtest-cli/master/speedtest.py | python -"
```

### lego

Obtains Let's Encrypt wildcard certificates via the DNS-01 challenge on INWX.
Runs on both hosts.

```bash
sudo mkdir -p /var/config/lego

printf "inwx-user" | sudo podman secret create inwx_username -
printf "inwx-pass" | sudo podman secret create inwx_password -
```

- The files land in `/var/config/lego/certificates/`, consumers mount that
  directory read-only.
- Renewal runs from `lego.timer` (see System).
- New domain: add it as `--domains` in `lego.container` and start once with
  `--renew-force`.

### adguard

DNS server of the home network on `192.168.2.13:53`, blocks ads. Web UI:
`adguard.reihungen.de`.

`AdGuardHome.yaml` is the whole configuration. The real password hash goes into
the deployed file only:

```bash
sudo mkdir -p /var/config/adguard /var/lib/adguard
sudo cp AdGuardHome.yaml /var/config/adguard/AdGuardHome.yaml
sudo podman exec caddy caddy hash-password          # paste the password, copy the $2a$... hash
sudo sed -i 's|\$2a\$14\$REPLACE_WITH_BCRYPT_HASH|<hash>|' /var/config/adguard/AdGuardHome.yaml
sudo systemctl restart adguard
```

AdGuard rewrites the file on start. Diff it against the repo copy after a
change in the UI.

Fixed IPv6 address for DNS:

```bash
sudo nmcli con mod enp1s0 +ipv6.addresses fd39:1295:99cc::13/64
sudo nmcli con up enp1s0
```

Router: announce `fd39:1295:99cc::13` as DNSv6 server (RDNSS and DHCPv6) and
`192.168.2.13` as DHCPv4 DNS server.

The local `*.reihungen.de` names are `filtering.rewrites` in `AdGuardHome.yaml`.
Check, the answer must be NOERROR without an answer section:

```bash
dig @192.168.2.13 AAAA jellyfin.reihungen.de
```

Still to clean up: the pihole data in `/var/lib/pihole*` on core1.

### paperless (paperless-ngx + postgres + redis)

Web UI: `paperless.reihungen.de` (port `8000`).

Two placeholders in `paperless.container` stay out of the repo:

- `REPLACE_WITH_SECRET_KEY`: Django secret key, a new one logs every user out.
- `dd.mm.yyyy`: personal dates that OCR must not pick as the document date.

Patch them into the deployed copy:

```bash
sudo cp paperless.container /etc/containers/systemd/paperless/paperless.container
sudo sed -i "s|REPLACE_WITH_SECRET_KEY|$(openssl rand -base64 64 | tr -d '\n')|; s|dd.mm.yyyy|<dates>|" \
  /etc/containers/systemd/paperless/paperless.container
sudo systemctl daemon-reload && sudo systemctl restart paperless
```

### immich (server + machine learning + postgres + valkey)

Web UI: `immich.reihungen.de`, also for scripts and the mobile app.

```bash
sudo mkdir -p /var/data/immich/library /var/data/immich/postgres /etc/containers/systemd/immich
sudo cp immich* /etc/containers/systemd/immich/
sudo systemctl daemon-reload
sudo systemctl start immich-server    # brings up postgres, valkey and machine learning too
```

- The first user who registers becomes the admin.
- Hardware transcoding is off until selected in the admin page under *Video
  transcoding settings*.
- A new Immich major version is a manual change of the tag `v3` in
  `immich-server.container` and `immich-machine-learning.container`.
- If a container restarts during a large import: `journalctl -k | grep -i oom`.
- The PhotoPrism backup is on rockrack in `/mnt/btrfs/backup/photoprism/`.

### homeassistant (home assistant + otbr + matter-server)

`otbr` is the OpenThread Border Router for the Thread radio (SkyConnect / ZBT-1
with RCP firmware):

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

In Home Assistant: Settings → Devices & Services → add *Open Thread Border
Router* with URL `http://127.0.0.1:8081`, then add *Thread*.

`matter-server` (matter.js) is the Matter controller, it runs as uid 1000:

```bash
sudo mkdir -p /var/config/matter-server && sudo chown 1000:1000 /var/config/matter-server
```

In Home Assistant: add the *Matter* integration with `ws://127.0.0.1:5580/ws`.

Commissioning a device: Companion app → Settings → Devices & Services → Add
device → Add Matter device. For a Thread device the phone needs the Thread
credentials first:

- Android: Companion app → Settings → Troubleshooting → Sync Thread credentials
- iOS: Thread integration → Configure → Send credentials to phone

The history is kept for 7 years in [victoriametrics](#victoriametrics).

#### Server page and alerts

Three files, copied whole to the same path below `/var/config/homeassistant`
on core1:

| File below `homeassistant/config/`                | Purpose                                             | After a change                                 |
|---------------------------------------------------|-----------------------------------------------------|------------------------------------------------|
| `packages/server_monitoring.yaml`                 | the sensors, the alert sensors and the six alerts   | actions `rest.reload` and `automation.reload`  |
| `blueprints/automation/homelab/server_alert.yaml` | when an alert sends which message                   | action `automation.reload`                     |
| `dashboards/server.yaml`                          | the *Server* dashboard                              | reload the browser page                        |

The actions are under Developer tools → Actions.

Once in `configuration.yaml`, then restart Home Assistant:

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

The sensors ask VictoriaMetrics once a minute. The thresholds are only in the
queries of the package file.

| Alert (names start with *Server:*)  | Reports                                                                                   |
|-------------------------------------|-------------------------------------------------------------------------------------------|
| Host not reporting                  | an exporter of core1 or core2 cannot be scraped                                           |
| Disk almost full                    | `/var` or anything mounted below `/var/mnt` is over 90 % full, or the media volume of core2 is not mounted |
| CPU too hot                         | CPU temperature above 85 °C; waits 10 minutes instead of 5                                |
| SMART problem                       | a disk fails its SMART health check or has bad sectors (attributes 5, 197, 198)           |
| Service failed                      | a systemd service is `failed` or was restarted more than 3 times in 15 minutes; every container is a service |
| USB disk SMART reading missing      | the last good weekly reading of a USB disk is older than 9 days                           |

The messages go to `notify.raphael` (Telegram):

1. A problem that lasts 5 minutes sends one message with the list of what is wrong.
2. A list that changes and stays changed for 5 minutes sends one more.
3. When the sensor was back at 0 for 10 minutes, the all-clear is sent.

Limits:

- If core1 is down nothing can alert.
- No all-clear while *Host not reporting* is active.
- A service that was stopped by hand is not reported.
- A failed service stays in the list until it runs again or
  `sudo systemctl reset-failed <name>` clears it.
- The rootless luegen container on core2 is not watched.

### victoriametrics

Runs on core1. Stores the history of Home Assistant and the metrics of
[monitoring](#monitoring) for 7 years.

On core1 the unit is in `/etc/containers/systemd/homeassistant/`:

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

Home Assistant writes to it with the *InfluxDB* integration: version 1.x, URL
`http://127.0.0.1:8428`, database `home_assistant`, user and password empty.

- Read only: <https://metrics.reihungen.de>
- Everything else: `ssh -L 8428:127.0.0.1:8428 core@192.168.2.13`, then
  `http://localhost:8428`

### monitoring

Three exporters, the same units on core1 and core2. VictoriaMetrics on core1
scrapes them (`victoriametrics/scrape.yml`).

| Unit                | Port | Delivers                                                                        |
|---------------------|------|---------------------------------------------------------------------------------|
| `node-exporter`     | 9100 | host metrics, failed and restarting systemd services, every `*.prom` file in `/var/lib/node-exporter/textfile` |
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

- The ports are open on the LAN without a login, read-only.
- The smartctl exporter must never see the USB disks of core2, every SMART
  query wakes them. See [usb-smart-read](#usb-smart-read).

A new host needs:

1. the setup above with its own `smartctl-exporter.<host>.conf`
   (`ls -l /dev/disk/by-id/ | grep ata-` shows the name of the SSD)
2. three more targets in `victoriametrics/scrape.yml`
3. its sensors in `homeassistant/config/packages/server_monitoring.yaml` and its
   gauges in `dashboards/server.yaml`; the alerts cover it without a change
4. [usb-smart-read](#usb-smart-read), if it has USB hard disks

### caddy

Reverse proxy with the lego certificate, one per host. `site/` is the hub page
`core1.reihungen.de` / `core2.reihungen.de`.

First deploy, here core1:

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

After a change:

| Changed file          | Action                                                        |
|-----------------------|---------------------------------------------------------------|
| `Caddyfile.<host>`    | copy, then `sudo systemctl start caddy-reload.service`        |
| `site/*`              | copy only, served live                                        |
| `caddy.container`     | copy, `daemon-reload`, `systemctl restart caddy.service`      |
| lego certificate      | nothing, `caddy-reload.path` reloads caddy automatically      |

Adding a service:

1. `Caddyfile.<host>`: new site block with `import cert` and `reverse_proxy`
2. `../adguard/AdGuardHome.yaml`: new `filtering.rewrites` entry
   `domain: name.reihungen.de`, `answer: 192.168.2.1x`
3. the same entry by hand in the deployed `/var/config/adguard/AdGuardHome.yaml`
   (it has the real password hash, do not copy over it): `sudo systemctl stop
   adguard`, edit, `sudo systemctl start adguard`
4. `site/links.<host>.js`: new entry, optional logo in `site/icons/`
5. the hostname table below
6. copy the Caddyfile and `links.js`, then
   `sudo systemctl start caddy-reload.service`

| Host  | Hostnames (`*.reihungen.de`)                                  |
|-------|---------------------------------------------------------------|
| core1 | core1 (hub), home, paperless, immich, adguard, spoolman, metrics |
| core2 | core2 (hub), jellyfin, jellyseerr, radarr, sonarr, prowlarr, sabnzbd, www.lügen.eu |

### luegen (www.lügen.eu)

Runs on core2 as a **rootless** container under its own user `luegen`. The
only site reachable from the internet.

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

Update:

```bash
sudo -u luegen XDG_RUNTIME_DIR=/run/user/$(id -u luegen) podman auto-update
```

Access: an unknown Telegram user gets their id in the bot reply, add it to
`ADMIN_IDS` in `luegen.container`.

### media stack (jellyfin, prowlarr, radarr, sabnzbd, sonarr)

Config folders, the containers run as uid 1000:

```bash
sudo mkdir -p /var/config/
cd /var/config/
sudo mkdir -p jellyfin prowlarr radarr sabnzbd sonarr
sudo chown 1000:1000 sonarr sabnzbd radarr prowlarr jellyfin
```

Download folders of sabnzbd:

```bash
mkdir /var/mnt/media/.incomplete_downloads
mkdir /var/mnt/media/Downloads
```

## System

### var-mnt-media

Mount of the media volume on core2. Once after the first mount:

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

Only on core2. Reads the SMART data of the USB hard disks once a week, because
every reading wakes them.

```bash
sudo cp usb-smart-read /usr/local/bin/ && sudo chmod 755 /usr/local/bin/usb-smart-read
sudo restorecon /usr/local/bin/usb-smart-read
sudo cp usb-smart-read.service usb-smart-read.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now usb-smart-read.timer
# reading by hand, wakes the disks
sudo systemctl start usb-smart-read.service
```

After a disk was removed for good, delete its file
`/var/lib/node-exporter/textfile/usb_smart_<serial>.prom`, or the alert stays.

## Storage

### Add hdd

```bash
# create physical volume, lsblk shows the name of the new disk
sudo pvcreate /dev/sdX
# add to volume group
sudo vgextend external /dev/sdX
# extend logical volume
sudo lvm lvextend -l +100%FREE /dev/mapper/external-media
# resize fs
sudo resize2fs /dev/mapper/external-media
```
