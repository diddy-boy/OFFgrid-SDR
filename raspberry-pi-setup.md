# OFFgrid-SDR on a Raspberry Pi 4B (with a 1024 × 600 display)

A step-by-step setup for running OFFgrid-SDR on a Raspberry Pi 4B with a small touchscreen and an RTL-SDR stick, contributed by Rednaz.

It has been tested with the hardware below. Other Pi models, screens and storage (such as an SD card) should work much the same, but haven't been tried.

## Hardware used

- Raspberry Pi 4B, 8 GB
- 128 GB M.2 2280 NVMe SSD (instead of an SD card)
- GeekPi Ultra-Thin ICE Tower fan
- Elecrow 7" 1024 × 600 monitor (RC070S)
- Logitech M170 mouse
- RTL-SDR Blog V4
- Optional, to run it off-grid: PN-939 power bank (20,000 mAh, 5 V)

## Software

- [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
- Raspberry Pi OS (64-bit), Debian Trixie, with the Raspberry Pi Desktop
- Chromium (latest)
- OFFgrid-SDR (latest `index.html` from this repository)

## 1. Install Raspberry Pi OS

Use Raspberry Pi Imager to install **Raspberry Pi OS (64-bit), Debian Trixie, with the Raspberry Pi Desktop**. Boot it, finish the first-run setup, then reboot.

## 2. Set the screen resolution

Go to **Preferences → Control Centre → Screens → HDMI-A-1 → Resolution** and choose **1024 × 576**. Then reboot.

> Why 1024 × 576 and not 1024 × 600? It's the nearest match the screen settings offer. Forcing 1024 × 600 with commands or the autostart configuration made the screen flicker, so it's better to let Wayland handle it. OFFgrid-SDR fits the 1024 × 576 screen fine.

## 3. Install Chromium

Recent Raspberry Pi OS Desktop images no longer include a web browser, so install Chromium:

```sh
sudo apt install chromium
```

## 4. Let Chromium use the RTL-SDR stick

Linux's TV-tuner driver grabs the stick as soon as it's plugged in, and then the browser can't reach it. These commands stop that driver loading and let your user account use the stick:

```sh
echo 'blacklist dvb_usb_rtl28xxu' | sudo tee /etc/modprobe.d/rtl-sdr-blacklist.conf
sudo modprobe -r rtl2832_sdr dvb_usb_rtl28xxu
echo 'SUBSYSTEM=="usb", ATTRS{idVendor}=="0bda", ATTRS{idProduct}=="2838", MODE="0666"' | sudo tee /etc/udev/rules.d/20-rtlsdr.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
```

Then **reboot**. This is the reboot that matters.

## 5. Get OFFgrid-SDR

Download the latest `index.html` from this repository, for example into `~/Downloads`.

## 6. Open it in Chromium

Open Chromium, then open the file with **Ctrl+O**, or type its address in the address bar:

- `file:///home/pi/Downloads/index.html?demo` for the **demo**: simulated stations, no stick needed. A good first check that everything works.
- `file:///home/pi/Downloads/index.html` for **real reception** with the stick.

(Change `pi` to your own user name if it's different.) Bookmark both.

**Graphics acceleration** (Chromium → Settings → System) works fine left on. If you see flicker or drawing problems on your screen, turning it off is worth a try.

## 7. Suggested settings

In OFFgrid-SDR's **Settings**, these suit a Pi 4B well:

- **Device**
  - RTL-SDR (a USB stick: the usual choice)
  - **Low-power mode**: on (for older or slower computers)
  - **Sample rate** (visible bandwidth): 1024 kHz
- **Display & Tuning**
  - **Keypad**: handy on a touchscreen
  - **Signal info popup**

Settings are saved as soon as you change them, so there's no need to reboot afterwards.

## 8. Use the stick

With `index.html` open (not the demo), plug in the RTL-SDR, press **Power on**, and choose your stick from the list Chromium shows.

## Running on a power bank

The Pi 4B, SSD, fan, screen and RTL-SDR V4 together draw roughly 5 to 7 W on FM, which is about 1.0 to 1.5 A at 5 V.

How long a power bank lasts depends on its usable output at 5 V (on the label; for the PN-939, at least 62.9 Wh or 12,580 mAh), its age, and losses in the cable. Allowing for the worst case, plan on about 5 to 6 hours from a 20,000 mAh bank. A new bank and a light load can last noticeably longer.

- Use a good, short cable. A cable rated for 6 A gave the best results.
- If the Pi shows its **low-voltage warning** (a lightning bolt), the supply is sagging. Its voltage converter shuts the Pi down safely rather than run it on too low a voltage, but a better cable or bank avoids the warning in the first place.

## If the stick isn't listed

- Check the stick is seen: `lsusb` should show `0bda:2838`.
- Check the TV driver isn't loaded: `lsmod | grep dvb` should show nothing. If it shows `dvb_usb_rtl28xxu`, redo step 4 and reboot.
- Unplug the stick, plug it back in, and press **Power on** again.
- In OFFgrid-SDR, **Settings → Backup → Save diagnostics log** saves a log you can attach to a GitHub issue.

---

*Thanks to Rednaz for writing and testing this guide.*
