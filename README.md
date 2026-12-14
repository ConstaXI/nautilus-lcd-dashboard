# nautilus-lcd-dashboard

A small system-monitor dashboard for the **Corsair Nautilus RS LCD** cap on Linux,
driven through [OpenLinkHub](https://github.com/jurkovic-nikola/OpenLinkHub).

![Dashboard at idle and under load](docs/preview.png)

The round screen is split in two halves:

| Left (cyan) | Right (orange) |
|---|---|
| CPU package power (W)¹ | GPU power draw (W) |
| CPU temperature | GPU temperature |
| busiest core % / total CPU % | GPU usage % |
| RAM used / total | VRAM used / total |
| outer arc: CPU usage, inner arc: RAM | outer arc: GPU usage, inner arc: VRAM |

Temperatures turn yellow at 72 °C and red at 85 °C. The screen refreshes once per second.

¹ Needs read access to the RAPL energy counter, see [CPU power](#optional-cpu-power).
Without it the header shows just `CPU`.

## Why

The Nautilus RS LCD module only has official support in iCUE (Windows). OpenLinkHub
drives it on Linux and ships a few preset screens, but has no free-form layout. This
script renders its own 480×480 frame with Pillow and pushes it to OpenLinkHub's
"Image / GIF" LCD mode through its HTTP API, so the screen can show anything.

## Requirements

- A Corsair Nautilus RS LCD cap (USB `1b1c:0c57` or `1b1c:0c55`), detected by
  **OpenLinkHub 0.9.6 or newer** with its service running (WebUI on `127.0.0.1:27003`)
- Python 3 with **Pillow** and **psutil**
- fontconfig and a monospace font. [JetBrains Mono](https://www.jetbrains.com/lp/mono/)
  is used when installed, otherwise the system monospace font
- Sensors:
  - CPU: AMD (`k10temp` or `zenpower`) or Intel (`coretemp`); power from RAPL
    (`intel-rapl:0`, present on both AMD and Intel)
  - GPU: AMD (`amdgpu`). The discrete card is picked automatically (the one with the
    most VRAM). NVIDIA GPUs are not supported yet: their fields show `--`/0

Arch / CachyOS:

```sh
sudo pacman -S python-pillow python-psutil ttf-jetbrains-mono
sudo pacman -S openlinkhub      # CachyOS repo; on Arch use the AUR (openlinkhub-bin)
```

Debian / Ubuntu: `sudo apt install python3-pil python3-psutil fonts-jetbrains-mono`,
plus OpenLinkHub from its releases page.

## Install

```sh
git clone https://github.com/ConstaXI/nautilus-lcd-dashboard.git
cd nautilus-lcd-dashboard
install -Dm755 lcd-dashboard ~/.local/bin/lcd-dashboard
install -Dm644 systemd/lcd-dashboard.service ~/.config/systemd/user/lcd-dashboard.service
systemctl --user daemon-reload
systemctl --user enable --now lcd-dashboard
```

The LCD is switched to OpenLinkHub's Image mode on start. To go back to one of
OpenLinkHub's preset screens, stop the service and pick a mode in the WebUI:

```sh
systemctl --user stop lcd-dashboard      # or `disable --now` to remove it from login
```

## Optional: CPU power

CPU power comes from the RAPL package energy counter,
`/sys/class/powercap/intel-rapl:0/energy_uj`. Since the PLATYPUS power side-channel
(CVE-2020-8694, CVE-2020-12912) the kernel makes it readable by root only. Reading it
lets a process estimate the energy other code spends, which in theory can leak secrets
such as cryptographic keys. The rule below grants read access to **your own user's
group only**, instead of to everyone. Weigh that before enabling it.

```sh
echo "ACTION==\"add\", SUBSYSTEM==\"powercap\", KERNEL==\"intel-rapl:0\", RUN+=\"/usr/bin/chgrp $(id -gn) /sys%p/energy_uj\", RUN+=\"/usr/bin/chmod 0440 /sys%p/energy_uj\"" \
  | sudo tee /etc/udev/rules.d/70-rapl-energy.rules
sudo udevadm trigger --action=add --subsystem-match=powercap
```

The running dashboard picks the value up on its own; no restart needed. To undo, delete
the rule and reboot.

## Usage

```
lcd-dashboard [--interval SECONDS] [--preview FILE] [--serial SERIAL] [--api URL]
```

| Option | Default | |
|---|---|---|
| `--interval` | `1` | seconds between LCD updates |
| `--preview FILE` | | render one frame with live data to `FILE` and exit, without touching the LCD |
| `--serial` | auto | LCD serial as shown by OpenLinkHub, if you have more than one |
| `--api` | `http://127.0.0.1:27003` | OpenLinkHub address |

Colours, thresholds and layout are constants at the top of the script and in `render()`.

## How it works

Every tick the script:

1. reads the sensors from `/sys` and psutil and draws the frame (2× supersampled, then
   downscaled, for smooth arcs);
2. uploads it as `dashboard.jpg` with `POST /api/lcd/upload`. Re-uploading under the
   same name replaces the cached image;
3. calls `POST /api/lcd/image` so the device drops the copy of the old frame it keeps.

Each update writes a ~30 KB file under OpenLinkHub's data directory, about 2.5 GB/day
at the default interval. Raise `--interval` if that matters to you.

## Troubleshooting

**OpenLinkHub lists no LCD and `/dev/hidrawN` is still owned by root.** If udev read
`99-openlinkhub.rules` before the package had created the `openlinkhub` user, it drops
the `OWNER` rule (`journalctl -u systemd-udevd` shows *Failed to resolve user
'openlinkhub'*), and `udevadm control --reload-rules` does not re-read an unchanged
file. Reboot, or:

```sh
sudo systemctl restart systemd-udevd
sudo udevadm trigger --action=add --subsystem-match=hidraw --subsystem-match=usb
sudo systemctl restart openlinkhub
```

**OpenLinkHub logs `panic ... close of closed channel`.** In 0.9.6, requesting Image
mode while the LCD is already in Image mode crashes that HTTP request. The script checks
the current mode first. If you script the API yourself, do the same.

**Liquid temperature / pump speed.** The Nautilus RS pump has no USB telemetry: the
pump and fans run from motherboard headers, so those values are not available to show.

## Tested with

Corsair Nautilus RS LCD (`1b1c:0c57`), OpenLinkHub 0.9.6, AMD Ryzen 9000-series CPU,
Radeon RX 9000-series GPU, Arch-based distribution (CachyOS).

## License

[MIT](LICENSE)
