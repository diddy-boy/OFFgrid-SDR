# Using an RTL-SDR stick on another computer (rtl_tcp)

OFFgrid-SDR can use an RTL-SDR stick plugged into **another computer on your network** (a Raspberry Pi in the shed, near a good aerial, say) as if it were plugged in here. It does it through two small programs on that computer:

- **rtl_tcp**, the stick's own network server, from the rtl-sdr tools;
- **websockify**, which passes rtl_tcp's data through unchanged. A web page can only make WebSocket connections, not the plain network connection rtl_tcp offers, so websockify sits between them.

```
 the stick ─USB─ rtl_tcp (port 1234) ─ websockify (port 1235) ─── your network ─── OFFgrid-SDR
               └──────────── the computer with the stick ───────────┘
```

Nothing else is needed: no account, no internet.

---

## Quick start (Raspberry Pi or other Linux)

On the computer with the stick, install both, once:

```sh
sudo apt install -y rtl-sdr websockify
```

Then start them:

```sh
hostname -I; rtl_tcp -a 127.0.0.1 -p 1234 & websockify 1235 127.0.0.1:1234
```

- The first thing it prints (from `hostname -I`) is that computer's address on your network, for example `192.168.1.30`.
- `127.0.0.1` means "this same computer": rtl_tcp only talks to websockify, and websockify is what your network sees.
- Ctrl+C stops websockify; `pkill rtl_tcp` stops rtl_tcp.

In OFFgrid-SDR:

1. Open **Settings → Device** and choose **rtl_tcp**. The commands above are shown there too, with **Copy** keys.
2. Enter the address (`192.168.1.30`), or the computer's name (`raspberrypi.local`). Port 1235 is assumed; add `:port` for another (`192.168.1.30:8000`).
3. Press **Test**. It says which stick it found and whether your network keeps up.
4. Press **Power on**.

The **TCP** badge under the frequency shows the connection: hover over it for the speed. If the connection drops, OFFgrid-SDR tries again every few seconds by itself.

**Open OFFgrid-SDR from the downloaded `index.html`,** or from an `http://` address. A page served over `https://` (such as the online demo) can't make websockify's plain `ws://` connection: the browser blocks it.

---

## Starting both at boot

To have the stick ready whenever the Pi is on, make each a service. Create `/etc/systemd/system/rtl_tcp.service`:

```ini
[Unit]
Description=rtl_tcp for OFFgrid-SDR
After=network.target

[Service]
ExecStart=/usr/bin/rtl_tcp -a 127.0.0.1 -p 1234
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

and `/etc/systemd/system/websockify-rtl.service`:

```ini
[Unit]
Description=websockify for rtl_tcp (OFFgrid-SDR)
After=network.target rtl_tcp.service

[Service]
ExecStart=/usr/bin/websockify 1235 127.0.0.1:1234
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Then:

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now rtl_tcp websockify-rtl
```

`systemctl status rtl_tcp` shows whether it's running. If you built rtl_tcp yourself (for a V4, below), it's in `/usr/local/bin`: change the `ExecStart` line to match (`which rtl_tcp` shows where it is).

---

## An RTL-SDR Blog V4 or V4L

The rtl_tcp from `apt` is older than the V4 and doesn't know its HF upconverter, so short wave won't work through it. Build the RTL-SDR Blog driver instead:

```sh
sudo apt purge -y '^librtlsdr' rtl-sdr
sudo apt install -y git cmake build-essential pkg-config libusb-1.0-0-dev
git clone https://github.com/rtlsdrblog/rtl-sdr-blog
cd rtl-sdr-blog && mkdir build && cd build
cmake .. -DINSTALL_UDEV_RULES=ON
make && sudo make install && sudo ldconfig
```

Then unplug the stick and plug it back in. OFFgrid-SDR recognises a V4 by its tuner (R828D) and tunes HF through the upconverter, without direct sampling. Other sticks (R820T, R820T2) use direct sampling below 24 MHz, as on USB.

**An RTL-SDR Blog V4L** ("V4 Lite") needs a driver new enough to know it: without one it hears nothing. RTL-SDR Blog's [V4L guide](https://www.rtl-sdr.com/V4L) has the current instructions (on Linux it builds Osmocom's own rtl-sdr, much as above). The driver recognises a V4L by the name in its EEPROM, but rtl_tcp only tells OFFgrid-SDR the tuner type, and a V4L's R828S reports itself as an R820T. So for a V4L, set *Settings → Device → Direct sampling* to **Off**: OFFgrid-SDR then sends HF frequencies as they are, and the driver tunes them through the V4L's upconverter. (Plugged in by USB, OFFgrid-SDR reads the name itself, and nothing needs setting.)

---

## Two sticks on one computer

Give each its own pair of ports, and choose each stick with `-d` (0 is the first, 1 the second):

```sh
rtl_tcp -d 0 -a 127.0.0.1 -p 1234 & websockify 1235 127.0.0.1:1234 &
rtl_tcp -d 1 -a 127.0.0.1 -p 1244 & websockify 1236 127.0.0.1:1244 &
```

In OFFgrid-SDR, `192.168.1.30` reaches the first, and `192.168.1.30:1236` the second. The last five addresses that worked are kept in the address box's list.

---

## Windows and macOS

- **Windows:** install the stick's WinUSB driver with [Zadig](https://zadig.akeo.ie), as for OFFgrid-SDR itself. Get `rtl_tcp.exe` from the rtl-sdr tools (the RTL-SDR Blog release for a V4), and websockify with Python: `pip install websockify`. Then, in two windows, run `rtl_tcp -a 127.0.0.1 -p 1234` and `websockify 1235 127.0.0.1:1234`. `ipconfig` shows the computer's address. Windows may ask to let websockify through the firewall: allow it on private networks.
- **macOS:** `brew install librtlsdr` gives rtl_tcp, and `pip3 install websockify` gives websockify. The same two commands then start them. The address is in *System Settings → Network*.

---

## The network

| Sample rate | Data | Bits per second |
|---|---|---|
| 1.024 MHz | 2.0 MB/s | 16 Mbit/s |
| 2.048 MHz | 4.1 MB/s | 33 Mbit/s |
| 2.4 MHz | 4.8 MB/s | 38 Mbit/s |

This flows all the time, whatever you're listening to.

- **A cable** at both ends is best.
- **On Wi-Fi,** a strong signal works. Test tells you whether it keeps up. If it only just does, choose a lower **Sample rate** in *Settings → Device*, or switch on **Low-power mode** (1.024 MHz, half the data).
- **On a slow link,** rtl_tcp queues up to 500 blocks of samples by default (about 30 seconds at 2.048 MHz), so a network that falls behind makes everything run late. Starting it with `-n 8` keeps only a few, so the sound drops a moment instead of falling behind: `rtl_tcp -a 127.0.0.1 -p 1234 -n 8`.

---

## When it doesn't work

**Test** says what it found, and the message points at the problem:

| Test says | What to check |
|---|---|
| No answer from the computer | The address; that the computer is on and on the same network; that its firewall lets port 1235 through. |
| Nothing on that port accepts a web page's connection | websockify isn't running, or is on another port. If you typed port 1234, that's rtl_tcp's own port: enter websockify's (1235). |
| websockify is running, but couldn't reach rtl_tcp | rtl_tcp isn't running, or is on another port from the one websockify passes to. |
| websockify answered, but rtl_tcp sent nothing | rtl_tcp is busy with another program, or couldn't open the stick (see below). |
| Something answered, but it isn't rtl_tcp | websockify is passing to another program's port. |
| The page was opened from an https:// address | Open the downloaded `index.html` instead. |

**rtl_tcp says `usb_claim_interface error -6`:** Linux's TV driver has taken the stick. Stop it, for good:

```sh
echo 'blacklist dvb_usb_rtl28xxu' | sudo tee /etc/modprobe.d/rtl-sdr-blacklist.conf
sudo modprobe -r rtl2832_sdr dvb_usb_rtl28xxu
```

then unplug the stick and plug it back in (or reboot).

**rtl_tcp says `No supported devices found`:** the stick isn't seen. Try another USB port or cable; `lsusb` should list it as `0bda:2838`.

**It worked, then stopped:** a stick that loses power, or a Pi whose power supply is too weak, drops off USB. Use the Pi's own power supply, and a powered USB hub if the stick runs hot.

---

## Good to know

- **No password.** Anyone on your network can use the stick through rtl_tcp. That's fine at home, but **don't open its ports to the internet** (no port forwarding on your router). To reach it from away, use a VPN to your home network.
- **One program at a time.** rtl_tcp serves one connection: close OFFgrid-SDR (or other SDR software) on one computer before using it from another.
- **Each stick keeps its own RF gain for each band** in OFFgrid-SDR, separate from the gains of a stick on USB, and the address goes into **Settings → Backup**.
- **Panorama** needs the stick on USB.
- **Bias-tee:** OFFgrid-SDR's bias-tee switch reaches the stick through rtl_tcp, for an LNA powered through the aerial cable.

---

OFFgrid-SDR's rtl_tcp input was tested against Osmocom's own `rtl_tcp` and the real `websockify`, unchanged, for both kinds of stick (R820T with direct sampling, and the V4's R828D), every failure message, losing and regaining the connection, and Seek.
