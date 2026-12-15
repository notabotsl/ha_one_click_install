# ha_one_click_install

One command turns a fresh Debian machine into a complete Home Assistant setup:
Ansible configures the host, and Docker Compose runs the services.

```bash
curl -fsSL https://raw.githubusercontent.com/notabotsl/ha_one_click_install/main/install.sh | sudo bash
```

Then open `http://<machine-ip>:8123` and create your Home Assistant account.

## What you get

| Component | What it does | URL / port |
|---|---|---|
| **Home Assistant** (container) | The core (host networking, Bluetooth via D-Bus, USB access) | `:8123` |
| **Mosquitto** | MQTT broker with authentication | `:1883` |
| **Zigbee2MQTT** | Zigbee coordinator to MQTT bridge (auto-discovered by HA) | `:8080` |
| **Node-RED** | Flow automations, with the Home Assistant nodes preinstalled | `:1880` |
| **ESPHome** | Builds and flashes ESP32/ESP8266 devices | `:6052` |
| **HACS** | Home Assistant Community Store (custom integrations/cards) | in HA |
| Matter server *(optional)* | Matter/Thread controller for HA | `ws://:5580/ws` |
| code-server *(optional)* | VS Code in the browser for editing configs | `:8443` |
| Caddy *(optional)* | HTTPS for Home Assistant with an automatic Let's Encrypt certificate | `:8443` |

Host extras: Docker CE from the official repository with container log rotation,
Bluetooth (BlueZ), Avahi/mDNS, unattended security upgrades, ModemManager disabled
so it doesn't grab USB radios, a daily backup timer, a [watchdog](#watchdog) that
repairs or reboots a stuck machine, and the `ha-stack` management command.

These containers replace the "add-ons" of Home Assistant OS. HA Container has no
Supervisor, so add-ons run as separate containers in the same compose project.

## Requirements

- Debian 12 (bookworm) or 13 (trixie). Ubuntu 22.04+ and Raspberry Pi OS 64-bit also work.
- amd64 or arm64. Home Assistant no longer ships 32-bit images.
- At least 2 GB RAM and 32 GB of storage. An SSD is strongly preferred over an SD card.
- A Zigbee USB coordinator (optional), e.g. Sonoff ZBDongle-E/-P, Home Assistant Connect ZBT-1, ConBee II/III, SMLIGHT.

## Install options

Pass options after `bash -s --`:

```bash
curl -fsSL https://raw.githubusercontent.com/notabotsl/ha_one_click_install/main/install.sh \
  | sudo bash -s -- --tz Europe/Madrid --with-matter
```

| Option | Effect |
|---|---|
| `--tz ZONE` | Set the host and container timezone |
| `--zigbee-device PATH` | Use this coordinator (`/dev/serial/by-id/...`) instead of autodetecting |
| `--zigbee-adapter TYPE` | `zstack`, `ember`, `deconz`, `zigate` or `zboss` |
| `--no-zigbee` / `--no-nodered` / `--no-esphome` / `--no-hacs` / `--no-backup` / `--no-watchdog` | Leave out that component |
| `--with-matter` / `--with-code-server` | Add that component |
| `--https DOMAIN` | Serve Home Assistant on `https://DOMAIN:8443` (see [HTTPS](#https-with-your-own-domain)) |
| `--https-port PORT` / `--https-challenge TYPE` / `--acme-dns-server URL` | HTTPS options, see below |
| `--https-email EMAIL` | Email for Let's Encrypt expiry notices (optional) |
| `--no-https` | Remove the HTTPS proxy |
| `--update` | Pull newer images during this run |
| `--branch NAME` | Install from another branch (remembered by later runs; `--branch main` to go back) |
| `-- <ansible args>` | Pass the rest to `ansible-playbook`, e.g. `-- -e ha_admin_user=me -v` |

Options are saved to `/etc/ha-stack/config.yml`, so re-runs keep them. Every
variable in [`group_vars/all.yml`](group_vars/all.yml) can be set in that file
(image tags, ports, passwords, backup schedule, and so on).

### What install.sh does

1. Checks the OS and architecture, and installs `git`, `python3-venv` and `python3-apt`.
2. Clones this repository to `/opt/ha-stack-installer`, or updates it on later runs.
3. Installs a recent `ansible-core` into `/opt/ha-stack-installer-venv` and the
   collections listed in `requirements.yml`.
4. Runs `site.yml` against `localhost`. The log goes to `/var/log/ha-stack-install.log`.

## Day-to-day: `ha-stack`

```text
sudo ha-stack status              # containers
sudo ha-stack logs zigbee2mqtt    # follow logs
sudo ha-stack restart homeassistant
sudo ha-stack update              # pull new images and recreate containers
sudo ha-stack backup              # back up now
sudo ha-stack credentials         # generated passwords
sudo ha-stack config              # edit /etc/ha-stack/config.yml
sudo ha-stack reconfigure --with-code-server   # re-run the installer
```

## After install: connect the pieces in Home Assistant

Go to **Settings → Devices & services → Add integration** and set up:

1. **MQTT**: broker `127.0.0.1`, port `1883`, user `mqtt`, and the password from
   `sudo ha-stack credentials`. Zigbee2MQTT devices then show up automatically.
2. **HACS**: follow the GitHub device-login flow.
3. **Matter** (if enabled): `ws://127.0.0.1:5580/ws`.
4. **Node-RED**: in Node-RED, add a *Home Assistant server* with base URL
   `http://host.docker.internal:8123` and a long-lived access token from your HA profile.
5. **ESPHome**: devices you flash are discovered automatically.

## Zigbee

The playbook looks in `/dev/serial/by-id/` for a known coordinator and guesses the
adapter type from its name (for example, ZBDongle-E/ZBT-1 → `ember`,
ZBDongle-P/CC2652 → `zstack`, ConBee → `deconz`). If it finds no stick and
`ha_zigbee2mqtt_enabled` is `auto` (the default), Zigbee2MQTT is skipped. Plug the
stick in and run `sudo ha-stack reconfigure` to add it.

If Home Assistant's built-in **ZHA** integration is already set up, `auto` also skips
Zigbee2MQTT: a coordinator can only serve one of them, and Zigbee2MQTT would
re-form the network ZHA's devices are paired to. Set `ha_zigbee2mqtt_enabled: true`
only after removing ZHA.

Zigbee2MQTT writes its own `configuration.yaml` (it stores the generated network key
there), so the playbook only seeds that file once. The MQTT credentials, serial port
and frontend settings come from `secrets/zigbee2mqtt.env` and always override it.
**Back up `zigbee2mqtt/data`**: if you lose the network key, you have to re-pair
every device.

## HTTPS with your own domain

Home Assistant can be served on `https://home.example.com:8443` through a Caddy
reverse proxy that gets and renews a Let's Encrypt certificate by itself.

By default Let's Encrypt checks domain ownership through DNS
([acme-dns](https://github.com/joohoi/acme-dns)), so **no inbound port is needed
for certificates** and ports 80/443 can stay closed. It works with any dynamic DNS
service, even one without an API, as long as you have a domain where you can add
CNAME records.

1. Give the HA machine a fixed LAN IP (a DHCP reservation on the router).
2. Run:

   ```bash
   sudo ha-stack reconfigure --https home.example.com --https-port 8443
   ```

   This registers an acme-dns account once (saved in `secrets/acme-dns.json`),
   builds a Caddy image with the acme-dns plugin, and prints the DNS records to add.
   Caddy stays off until they exist; everything else installs normally.
3. Add the two records at the DNS host of your domain:

   ```text
   home.example.com.                  CNAME  yourname.your-ddns.net.
   _acme-challenge.home.example.com.  CNAME  <id>.auth.acme-dns.io.
   ```

4. On the router, forward **TCP 8443** to the HA machine's port 8443.
5. Run the same `reconfigure` command again. Caddy starts and gets the certificate.
6. In Home Assistant, go to **Settings → System → Network** and set the Internet
   URL to `https://home.example.com:8443`.

| Setting | Default | Meaning |
|---|---|---|
| `ha_https_domain` (`--https`) | empty | Hostname to serve; empty = no HTTPS |
| `ha_https_port` (`--https-port`) | `8443` | Port Caddy listens on and the router forwards |
| `ha_https_challenge` (`--https-challenge`) | `acme-dns` | `http` = classic validation; needs 80+443 forwarded and port 443 |
| `ha_acme_dns_server` (`--acme-dns-server`) | `https://auth.acme-dns.io` | Use your own acme-dns instance if you prefer |
| `ha_https_ip_ban` | `true` | Ban IPs after 5 failed HA logins |

The playbook adds a managed `http:` block to `homeassistant/configuration.yaml`
(`use_x_forwarded_for` and `trusted_proxies` for 127.0.0.1, plus IP banning). If
that file already has its own `http:` section, the run stops and asks you to remove
it. `http://<ip>:8123` keeps working on the LAN. `--no-https` removes it all.

Troubleshooting:

- `sudo ha-stack logs caddy` shows certificate errors. Check that
  `dig CNAME _acme-challenge.home.example.com` returns the acme-dns name.
- Nothing reaches the machine from outside: compare the router's WAN IP with
  `curl ifconfig.me`. If they differ, your ISP uses CGNAT and port forwarding can't
  work; use Tailscale or Nabu Casa instead.
- The URL fails at home but works on mobile data: the router doesn't support NAT
  loopback. Add a local DNS entry pointing `home.example.com` at the LAN IP. Caddy
  listens on the same port on the LAN, so the same URL then works everywhere.

This exposes Home Assistant to the internet. Use a strong password and turn on
multi-factor authentication in your HA profile. The other web UIs (Node-RED,
ESPHome, Zigbee2MQTT) stay LAN-only.

## Remote provisioning

You can also run the playbook from your workstation:

```bash
cp inventory/remote.example.yml inventory/remote.yml   # edit host/user
ansible-galaxy collection install -r requirements.yml -p collections
ansible-playbook -i inventory/remote.yml site.yml -K
```

## Layout on the target

```text
/opt/ha-stack/
├── compose.yml              # generated, do not edit
├── homeassistant/           # HA /config (yours; seeded only once)
├── mosquitto/{config,data,log}
├── zigbee2mqtt/data/
├── nodered/                 # settings.js is managed; flows are yours
├── esphome/  matter/  code-server/
├── caddy/{etc,data,config,build}  # HTTPS proxy (data holds the certificates)
└── secrets/                 # credentials.yml, *.env (root only, 0600)
/etc/ha-stack/config.yml     # your settings
/var/backups/ha-stack/       # daily archives (7 kept by default)
```

## Backups and restore

`ha-stack-backup.timer` runs daily at 03:30. It archives `/opt/ha-stack`, including
the secrets, and takes a consistent `sqlite3 .backup` copy of the HA database. Every
installer run (`install.sh`, `ha-stack reconfigure`) also takes a backup first when
a stack already exists (`ha_backup_before_changes: false` turns that off). Both count
towards the 7 archives kept. To restore:

```bash
sudo ha-stack stop
sudo tar -xzf /var/backups/ha-stack/ha-stack-YYYYmmdd-HHMMSS.tar.gz -C /opt
sudo tar -xzf /var/backups/ha-stack/ha-stack-YYYYmmdd-HHMMSS.tar.gz -C /opt/ha-stack/homeassistant home-assistant_v2.db
sudo ha-stack start
```

Copy the archives off the machine as well, for example to a NAS or with
`rclone`/`restic`. Home Assistant's own backups (Settings → System → Backups) are
a good second layer.

## Watchdog

The Debian `watchdog` daemon runs `/etc/watchdog.d/ha-health` every 10 seconds
([watchdog(8)], "TEST DIRECTORY"). Nothing is checked during the first 5
minutes after boot.

| Problem | For | Action |
|---|---|---|
| Home Assistant does not answer on `:8123` (container running) | 5 min, counted from the container start at the earliest | Restart the container. If it is still down 150 s later, reboot |
| Default gateway does not answer ping (checked only once it has answered since boot) | 5 min | Reboot |
| Root filesystem not writable | at once | Reboot |

Reboots are limited to one per cause every 6 hours, and HA restarts to one
per 15 minutes, so a router outage cannot become a reboot loop. A stopped
HA container (`ha-stack stop`) is left alone. Before a reboot,
`dmesg`, `/proc/interrupts` and `top` are saved in `/var/log/ha-watchdog/`
(the newest 20 are kept). Actions are logged: `journalctl -t ha-watchdog`.
A kernel panic reboots after 10 s (`kernel.panic`).

If the machine has a hardware watchdog (`/dev/watchdog`), the daemon arms it
with a 60 s timeout, so a hung kernel is reset too
(`ha_watchdog_hardware: auto`; `false` to leave it unarmed). The daemon's
built-in `ping` and `temperature` checks are not used: ping reboots with no
rate limit, and the temperature check powers the machine off
([watchdog.conf(5)]).

- **Pause** (maintenance, router work): `sudo touch /etc/ha-watchdog.disable`;
  remove the file to resume. The hardware timer keeps being fed.
- **Test the check** without acting: `sudo /etc/watchdog.d/ha-health test; echo $?`
  (0 = healthy, 30 = disk, 101 = network, 111 = Home Assistant).
- **Disarm**: set `ha_watchdog_hardware: false` and reconfigure, or
  `sudo systemctl stop watchdog && sudo systemctl stop wd_keepalive`. On a
  clean stop the daemon disarms the timer, unless the driver was loaded with
  `nowayout=1`. Debian starts `wd_keepalive` when `watchdog` stops, which
  keeps the timer fed, so stop it second.
- **Turn off**: `sudo ha-stack reconfigure --no-watchdog`, then
  `sudo systemctl disable --now watchdog && sudo systemctl stop wd_keepalive`.

Settings (`ha_watchdog_*`) are in `group_vars/all.yml`.

[watchdog(8)]: https://manpages.debian.org/trixie/watchdog/watchdog.8.en.html
[watchdog.conf(5)]: https://manpages.debian.org/trixie/watchdog/watchdog.conf.5.en.html

## Security notes

- Every web UI is password-protected with generated credentials, and MQTT does not
  allow anonymous clients.
- Docker-published ports bypass `ufw`/`iptables` INPUT rules. Keep this machine on
  a trusted LAN and use a VPN (WireGuard/Tailscale) or Nabu Casa for remote access.
  Don't port-forward these services. The one exception is the port of the
  optional [HTTPS proxy](#https-with-your-own-domain), which only exposes
  Home Assistant.
- Home Assistant runs `privileged` with host networking, as the official
  container docs recommend for USB and Bluetooth.

## Uninstall

```bash
sudo docker compose --project-directory /opt/ha-stack down
sudo systemctl disable --now ha-stack-backup.timer
sudo rm -rf /opt/ha-stack /opt/ha-stack-installer /opt/ha-stack-installer-venv /etc/ha-stack \
  /usr/local/bin/ha-stack /usr/local/sbin/ha-stack-backup /etc/systemd/system/ha-stack-backup.*
```
