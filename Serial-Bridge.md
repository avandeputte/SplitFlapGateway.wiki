# The virtual serial bridge (splitflap-os over MQTT)

In configurations **E and F** of [Choosing a Configuration](Choosing-a-Configuration), the
[Gateway](Gateway) owns the RS-485 bus and [splitflap-os](Using-splitflap-os) provides the
content. But splitflap-os expects a serial port. The bridge —
`sfgw_serial_bridge.py`, from the [Gateway](Gateway) repository — closes that gap: it creates
a **virtual serial port (PTY)** on the Pi that behaves exactly like a physical USB-RS485
adapter, except the frames ride the gateway's MQTT instead of a cable. Any application that
can open a serial port can use it transparently.

```
Application  <-->  /tmp/ttyVSF0  <-->  sfgw_serial_bridge  <-->  MQTT  <-->  Gateway  <-->  RS-485 bus
```

- **Write** to the virtual port → frame published to `splitflap/send` → gateway transmits on the bus
- **Bus frame received** → gateway publishes to `splitflap/rx` → written to the virtual port → application reads it

## What you need

| Requirement | Notes |
|---|---|
| Linux | Uses POSIX PTYs — not available on macOS or Windows |
| Python 3.7+ | The setup script installs Python and pip if missing |
| `paho-mqtt` | Installed by the setup script (see the PEP 668 note below) |
| An MQTT broker | Mosquitto recommended; the setup script can install it |

## One-command install

```bash
curl -fsSL https://raw.githubusercontent.com/avandeputte/SplitFlapGateway/main/MQTTtoVirtualSerialDevice/SplitFlapGatewaySetup.sh | bash
```

(or `wget -qO- <same URL> | bash`.)

The installer is interactive — run it in a real terminal, not from cron. It walks you
through everything on this page: it downloads the bridge, offers to install and configure
Mosquitto, installs `paho-mqtt`, writes a config file, creates a systemd service, and
prints the exact MQTT values to enter on the gateway's **Settings** page, including this
machine's LAN IP. It can even install splitflap-os for you, pre-pointed at the virtual
port (see [below](#pointing-splitflap-os-at-the-virtual-port)).

If you'd rather inspect before running — always a good habit for `curl | bash` — download
the script first, read it, then run `bash SplitFlapGatewaySetup.sh`.

### If pip refuses: `externally-managed-environment`

Newer distros (Debian 12+, Ubuntu 23.04+, recent Raspberry Pi OS) protect the system
Python (PEP 668), so a bare `pip3 install paho-mqtt` is blocked. The setup script handles
this automatically; manually, pick one:

| Option | Command |
|---|---|
| Distro package (preferred) | `sudo apt install python3-paho-mqtt` |
| pip into your home dir | `pip3 install --user --break-system-packages paho-mqtt` |
| Virtual environment | `python3 -m venv ~/sfgw-venv && ~/sfgw-venv/bin/pip install paho-mqtt`, then run the bridge with `~/sfgw-venv/bin/python3` |

## The MQTT broker (Mosquitto)

The bridge and the gateway meet at an MQTT broker. If you don't have one,
**[Mosquitto](https://mosquitto.org)** is free and lightweight and can run on the same Pi
as the bridge. Answer "yes" when the setup script offers it, and it will install
Mosquitto, open a **network listener on port 1883** (a default install only listens on
localhost, which the gateway — a separate device — cannot reach), optionally set a
username/password, and enable it on boot.

> Already running [Home Assistant](Home-Assistant) with the Mosquitto broker add-on?
> That's a broker too — point the gateway and the bridge at it instead of installing
> another one.

Manual install, if you prefer:

```bash
sudo apt install mosquitto mosquitto-clients
sudo systemctl enable --now mosquitto
```

Then create `/etc/mosquitto/conf.d/splitflap.conf` so the gateway can connect over the LAN:

```
listener 1883 0.0.0.0
allow_anonymous true
```

For password protection, use `allow_anonymous false` plus
`password_file /etc/mosquitto/passwd`, create the file with
`sudo mosquitto_passwd -c /etc/mosquitto/passwd <username>`, and restart with
`sudo systemctl restart mosquitto`.

### Pointing the gateway at the broker

On the gateway's web UI **Settings** page, MQTT section — using the broker machine's
**LAN IP, never `localhost`** (the gateway connects over the network):

| Field | Value |
|---|---|
| Broker Host / IP | The broker machine's LAN IP (find it with `hostname -I`) |
| Port | `1883` |
| Topic Prefix | `splitflap` |
| Username / Password | Only if you configured authentication |

Click **Save MQTT**, then **Test Connection**. If the broker machine's IP can change, set
a DHCP reservation on your router.

## Running as a systemd service

The setup script creates and enables the service; where you install decides its flavour:

| Install location | Service type | Requires sudo |
|---|---|---|
| `~/sfgw` or anywhere under `$HOME` | User service (`systemctl --user`) | No |
| `/usr/local/bin`, `/opt/sfgw`, … | System service (`systemctl`) | Yes |

```bash
sudo systemctl status sfgw-bridge      # system service
journalctl -u sfgw-bridge -f           # live logs

systemctl --user status sfgw-bridge    # user service
journalctl --user -u sfgw-bridge -f
```

Settings live in a config file the script writes — `/etc/sfgw-bridge.conf` (system) or
`~/.config/sfgw-bridge/config.ini` (user), created `chmod 600` to protect credentials:

```ini
[mqtt]
broker   = 192.168.1.50
port     = 1883
prefix   = splitflap
user     =
password =

[bridge]
link    = /tmp/ttyVSF0
verbose = false
```

Restart the service after editing.

## Command-line options

You can also run the bridge by hand — `python3 sfgw_serial_bridge.py --broker 192.168.1.50 -v`.
Command-line arguments override the config file:

| Option | Description | Default |
|---|---|---|
| `--config FILE` | Path to config file | Auto-detected |
| `--broker HOST` | MQTT broker hostname or IP | `localhost` |
| `--port N` | MQTT broker port | `1883` |
| `--prefix STR` | MQTT topic prefix | `splitflap` |
| `--link PATH` | Symlink path for the virtual port | `/tmp/ttyVSF0` |
| `--user STR` | MQTT username | — |
| `--password STR` | MQTT password | — |
| `-v` / `--verbose` | Print each bridged frame | off |

## The two MQTT topics

| Direction | Topic | Format | Description |
|---|---|---|---|
| Bridge publishes | `splitflap/send` | `m9h\n` | Raw frame to transmit on the bus |
| Bridge subscribes | `splitflap/rx` | `{"ts":...,"wt":"...","command":"m5-A"}` | Frames received from the bus |

The `command` field in the received JSON is the frame without its trailing newline; the
bridge re-adds it before writing to the PTY.

## Pointing splitflap-os at the virtual port

The setup script can do this for you: it offers to clone
[csader/splitflap-os](https://github.com/csader/splitflap-os), set `"serial_port"` in
`server/settings.json` to the virtual port (e.g. `/tmp/ttyVSF0`), and run the splitflap-os
installer with `--skip-network` (the Pi is already on your network, so it doesn't need the
WiFi-hotspot fallback). Afterwards splitflap-os is reachable at
`http://<the-Pi's-LAN-IP>` and drives the display through the bridge.

Doing it by hand instead: clone splitflap-os, set `"serial_port": "/tmp/ttyVSF0"` in
`server/settings.json`, and run `sudo bash setup/install.sh --skip-network`.

Two things to keep in mind:

- The **bridge service must be running** so the virtual port exists when splitflap-os opens it.
- If splitflap-os ever regenerates its configuration, re-set `"serial_port"` in
  `<install-dir>/server/settings.json` and restart it.

## Diagnostics

The port itself is easy to exercise — it behaves like a raw serial port. Use `cat` for
monitoring rather than `screen` or `minicom`; terminal emulators reconfigure the PTY and
may interfere.

```bash
cat /tmp/ttyVSF0 &          # monitor all bus traffic
printf 'm*h\n' > /tmp/ttyVSF0   # home all modules
```

If the bridge runs but nothing comes back:

1. **Check the journal for the subscription confirmation** —
   `journalctl -u sfgw-bridge -n 20` should show
   `Subscribed OK: splitflap/rx (mid=1 qos=(0,))`.
2. **Verify the gateway is publishing** — `mosquitto_sub -h <broker> -t '#' -v` should
   show `splitflap/rx` messages when the bus is active.
3. **Split the path** — if a `printf` to the port shows up on the bus but nothing returns
   on the PTY, the problem is in the MQTT subscription path. Run with `-v` for per-frame
   logging.

## How it works

The bridge creates a Linux PTY (pseudo-terminal) pair. The **master** side is held by the
bridge process; the **slave** side is what applications open, exposed via the symlink at
`/tmp/ttyVSF0` — the bridge also keeps the slave open itself so the PTY isn't destroyed
when no application has it open. The slave is configured in **raw mode** (all termios
flags zero): no echo, no line buffering, no `\n` → `\r\n` translation — which is what
makes it indistinguishable from a physical serial port.

Two concurrent paths run inside the bridge:

- **MQTT → PTY:** the paho `on_message` callback receives `splitflap/rx`, extracts the
  `command` field, appends `\n`, and writes it to the master fd.
- **PTY → MQTT:** a reader thread `select()`s on the master fd, accumulates bytes until
  `\n`, and publishes each complete line to `splitflap/send`.

---
**Canonical source:** the bridge, the setup script and the full README live in
[`MQTTtoVirtualSerialDevice/`](https://github.com/avandeputte/SplitFlapGateway/tree/main/MQTTtoVirtualSerialDevice)
in the [SplitFlapGateway](https://github.com/avandeputte/SplitFlapGateway) repository
(CC BY-NC-SA 4.0).

**Next:** [Choosing a Configuration](Choosing-a-Configuration) (E/F) · [Using splitflap-os](Using-splitflap-os)
