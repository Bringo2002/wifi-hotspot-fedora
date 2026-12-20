# Wi-Fi client + hotspot at the same time on Fedora

Share your laptop's Wi-Fi connection through a hotspot **while staying connected to that same Wi-Fi**, using one card (concurrent managed + AP mode). Uses `hostapd` + `dnsmasq` on a virtual interface `ap0`, wrapped in a systemd service so no terminal needs to stay open.

Tested on Fedora (Workstation) with an Intel Wi-Fi card, NetworkManager, firewalld.

## How it works

- A virtual AP interface `ap0` is created on top of the real Wi-Fi interface.
- NetworkManager is told to ignore `ap0` (otherwise it flips it to station mode and the card runs out of slots).
- `hostapd` runs the access point, `dnsmasq` hands out DHCP, firewalld does NAT and forwarding.

## Requirements

1. **Card must support concurrent client + AP.** Check:
   ```bash
   iw list | grep -A 10 "valid interface combinations"
   ```
   You need a line like:
   ```
   #{ managed } <= 1, #{ AP, P2P-client, P2P-GO } <= 1, ... #channels <= 1
   ```
   `#channels <= 1` means the hotspot **must use the same channel** as the Wi-Fi you are connected to.
2. Packages:
   ```bash
   sudo dnf install hostapd dnsmasq
   ```

## Setup

1. Find your Wi-Fi interface name and current channel:
   ```bash
   nmcli device                                  # row with TYPE wifi, e.g. wlp0s20f3
   iw dev <interface> info | grep channel        # e.g. channel 9 (2452 MHz)
   ```
2. Edit `hotspot-up` and `hotspot-down`: set `WIF=` to your interface name.
3. Copy `hostapd-ap0.conf.example` to `hostapd-ap0.conf`, then set `channel=` (to match step 1), `ssid=`, and `wpa_passphrase=`.
4. Install the files:
   ```bash
   sudo install -m 755 hotspot-up hotspot-down /usr/local/bin/
   sudo install -m 600 hostapd-ap0.conf /etc/hostapd-ap0.conf
   sudo install -m 644 hotspot.service /etc/systemd/system/
   sudo install -m 644 90-ap0-unmanaged.conf /etc/NetworkManager/conf.d/
   sudo nmcli general reload
   sudo systemctl daemon-reload
   ```

## Usage

```bash
sudo systemctl start hotspot     # on
sudo systemctl stop hotspot      # off
systemctl status hotspot --no-pager
journalctl -u hotspot -b --no-pager | grep -v -E "Module|#[0-9]" | tail -30
```

Healthy status is `active (exited)` (the daemons run in the background), and the log shows `ap0: AP-ENABLED`.

Always stop it with `systemctl stop hotspot` so nothing is left behind. Do not run `hostapd` manually at the same time.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `ip link set ap0 up` says `Device or resource busy` | NetworkManager grabbed `ap0`. Make sure `90-ap0-unmanaged.conf` is installed and reloaded, then recreate `ap0`. `iw dev ap0 info` must show `type AP`. |
| `nl80211: kernel reports: Match already configured`, then a `hostapd` segfault | Another `hostapd` is already using `ap0`. `sudo pkill hostapd; sudo iw dev ap0 del`, then start the service. The segfault is only `hostapd` crashing in its error cleanup. |
| `hostapd` fails to start or clients drop | Channel mismatch. Check `iw dev <interface> info \| grep channel` and update `channel=` in `/etc/hostapd-ap0.conf`. Routers on auto-channel can change it, so pin the router's channel if possible. 5 GHz DFS channels (52-144) usually cannot host an AP. |
| Phone connects but has no internet | Check `sysctl net.ipv4.ip_forward` is `1`, `firewall-cmd --zone=<uplink zone> --query-masquerade` is `yes`, and the explicit FORWARD rules from `hotspot-up` exist. Check the uplink zone with `firewall-cmd --get-zone-of-interface=<interface>` (script assumes `FedoraWorkstation`). |
| Names don't resolve on clients | DHCP hands out `8.8.8.8`. Change `--dhcp-option=6,...` in `hotspot-up` if Google DNS is blocked on your network. |
| `Too many open files in system` from `iw` | Driver interface limit. Remove leftovers with `sudo iw dev ap0 del`, or reboot. |

## Notes

- Everything except the NetworkManager config and installed files is runtime-only (`ap0`, IP, firewall rules) and is recreated each time the service starts.
- Auto-start at boot is not recommended: the hotspot needs the laptop already connected to Wi-Fi, on a known channel.
- Hotspot subnet is `192.168.50.0/24`, gateway `192.168.50.1`.
- Don't commit your real `hostapd-ap0.conf` (it holds the password). It is in `.gitignore`.
