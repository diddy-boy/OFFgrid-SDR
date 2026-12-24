# OFFgrid-SDR

**A complete radio receiver in a single file. No installation, no internet, no account: plug in an RTL-SDR stick, open the page, and listen.**

OFFgrid-SDR is a software-defined radio receiver that runs entirely in your web browser from one file, `index.html`. With an RTL-SDR stick and an antenna it receives long, medium and short wave, FM, airband, VHF and UHF, DAB, DRM and DRM+ digital radio, AM stereo and the US and Canadian weather radio, with dozens of decoders, on almost any computer. It can also use an SDRplay RSP across your network, through SDRplay's SDRconnect.
The operating system is irrelevant. run up on a Chromebook, Mac, Linux or Windows. Even Safari will work in Demo mode or with SDR connect.

**Try it live:** [Open the interactive demo mode in your browser](https://diddy-boy.github.io/OFFgrid-SDR/index.html?demo) (no stick or install required; Ctrl-click, or ⌘-click on a Mac, to open it in a new tab) — or [download `index.html`](https://github.com/diddy-boy/OFFgrid-SDR/blob/main/index.html) to run offline with your RTL-SDR, or with an SDRplay RSP through SDRconnect across your network.


![OFFgrid-SDR on FM, with RDS and the tuning dial](screenshots/FM.png)

## What's new in 3.7

DRM pictures and news pages that follow the programme, a tidier, friendlier interface, and SDRconnect and rtl_tcp carrying on in the background.

- **DRM pictures and news pages follow the programme you're listening to.** On a station with several programmes, each programme's SlideShow and Journaline are now its own: before, one programme's pictures could show (and be kept) under another's name, and a picture the station describes only now and then could never arrive whole. Found while testing with a DRM+ station carrying three programmes, which now plays for an hour with nothing lost: sound, text, every Journaline page and its pictures. The demo's OFFgrid Trio (11.800 MHz) has a picture for OFFgrid Two alone, to show it.
- **SDRconnect and rtl_tcp keep decoding in a background tab**, as a USB stick always has: muted on ISM behind another tab, say, and every sensor is still heard. Until now they stopped until the tab was shown again.
- **ISM's Undecoded list** reads pulse position signals (most cheap thermometers) right, where a stray pulse had made it show rows of nothing but 0s.
- **A friendlier start:** before Power on, the waterfall says the receiver is off and what Power on will do with your chosen device (a USB stick, or SDRconnect or rtl_tcp at its address), with its own **Power on** key and the main keyboard shortcuts.
- **Interface size** (*Settings → Display*), 125% to 200%, for very large or high-resolution screens. Sizes too big for the window are greyed out, and a size that no longer fits steps down until there's room again.
- **Memories** show the stored ones and a row or two of free slots; **Show all** for the rest.
- **Small screens:** the spectrum bar's keys wrap to a second row only where they have to, the band name stays readable, and the left rail fits a 1366 × 768 screen in full screen.
- **Easier to read:** status lights readable when off, unavailable keys dimmed but readable, the keypad key inside the frequency display, and a proper Panels key.

## What came in 3.6

Weather balloons, aircraft over the oceans, utility meters, and DRM+ playing a real station.

- **Radiosondes: the weather balloons** (the **Sondes** key on the ISM tab, **More → Sondes**, or AUTO on 400–406 MHz). Most weather services launch a balloon twice a day carrying a Vaisala RS41 sonde, which sends its position, height, speed and temperature every second up to its burst at 25–35 km and back down. Every RS41 in view is read at once, listed with its height, climb, distance and bearing, its temperature, whether it has burst and, coming down, a rough guess at where it will land, with its track on the map.
- **HFDL: aircraft datalink on HF** (**More → HFDL**, or AUTO on an HFDL channel). Aircraft over the oceans keep in touch with 16 ground stations round the world on 2–22 MHz. Every channel in view is read at once: the ground stations' squitters, aircraft logging on, position reports and ACARS messages, listed by aircraft and on the map. It needs an HF aerial and an RTL-SDR in direct sampling, a V4, an upconverter or an RSP. Built to the standard and tested on the demo's signals, but **not yet on a real HFDL station**: an I/Q recording of one would be welcome.
- **Utility meters** (the ISM list's new **Meters** filter): Europe's **Wireless M-Bus** water, heat, gas and electricity meters on 868 MHz (encrypted ones read once you give their key), and the US's **Itron ERT** and **Neptune R900** meters on 915 MHz.
- **31 more ISM sensors** from rtl_433, the ones common in the UK and Europe:
  - **home energy monitors** (CurrentCost, Efergy, OWL): the house's power in watts as it changes;
  - **oil tank gauges** (Watchman Sonic, Tekelek and others), with the tank's level over time: when it was last refilled, how much has gone since, and how fast;
  - more **tyre sensors** (Hyundai and Kia, Mazda and Fiat, Nissan, Honda, BMW and Mini, Subaru, GM, Steelmate);
  - more **weather stations and thermometers** (Cotech, Eurochron, Globaltronics from Lidl and Aldi, Conrad, Esperanza, ThermoPro meat thermometers);
  - **alarm sensors** (Kerui, Honeywell ActivLink, Visonic PowerCode, Yale).
- **DRM+ now plays real stations.** Checked for the first time on off-air recordings from three transmitters: **Avtoradio** and **Comedy Radio** in St Petersburg (xHE-AAC and AAC), a **BBC** trial (BBC Radio nan Gàidheal), and **Brazil's trial** in Brasília (Jazz Radio on 4-QAM, Surround Radio on 16-QAM). Every station's name, text and sound came through. Three bugs the demo had hidden were found and fixed on the way. (Thanks to **Jan van Katwijk** for the recordings.)
- **DRM decodes in about half the time** (DRM+ in about 40%), with exactly the same results, so DRM+ no longer drops out on a laptop and short-wave DRM has more room on a Raspberry Pi.
- **Raspberry Pi 4:** DRM and DAB sound now play (the Pi's browser ran out of room for the sound decoders), the DAB demo is much lighter, and there's a new **[Raspberry Pi setup guide](raspberry-pi-setup.md)**. (Thanks to **Rednaz** for the guide and his careful testing.)
- **The demo keeps decoding in a background tab**, as a real stick always has.
- **Fixed:**
  - settings that looked lost after a reload (they were kept, but the Settings window showed them unset);
  - the demo's sound breaking up after a visit to the Sondes demo;
  - typing in a box going to the frequency keypad;
  - Peak, Avg and Alerts looking broken in Low-power mode (they're now greyed out while it pauses them).

The full list is in the app's help panel (**?**).

---

## Quick start

OFFgrid-SDR is **one file**, `index.html`. Everything else here is documentation and licences.

1. **Download `index.html`:** click it in the file list above, then **Download raw file**. (For everything, use **Code → Download ZIP**.)
2. **Open it** in Google Chrome or Microsoft Edge (or another Chromium-based browser).
3. **Plug in the stick,** press **Power on**, and choose the stick in the browser's window when it asks.

If no stick is plugged in, OFFgrid-SDR says so and tells you what to do. If you've also set up an SDRplay RSP (see below), it uses that instead.

**No stick yet?** Open `index.html?demo` for **demo mode**: simulated stations that show off every feature, including FM stereo with RDS (and its other frequencies), fading shortwave, SSB and Morse, AM stereo (C-QUAM), weather fax, RTTY, NAVTEX, DSC, SSTV in USB and LSB, PSK, FT8, FT4, WSPR, time stations, ACARS, APRS, AIS, Hellschreiber, a weather radio station sending SAME alerts, a DAB multiplex, four DRM stations (one carrying two programmes and a news service, one fading by skywave), a DRM+ station in the FM band with sound, the long-wave time stations (MSF, DCF77 and JJY), aircraft on ADS-B around Manchester Airport, two weather balloons near 403 MHz, aircraft on HFDL over the Atlantic, the sensors around a house on 433 MHz (an energy monitor and an oil tank gauge among them, and more on 868, 915 and 315 MHz), utility meters on 868 and 915 MHz, and the famous "Buzzer". Press **Power on**, then pick a station from the **Demo stations** list.

**Keeping up to date:** press **Check for updates** in the help panel (**?**). To update, put the new `index.html` in place of the old one. Your settings and memories are kept, though it's worth exporting a backup first (**Settings → Backup**).

### One-time driver setup

- **Windows:** run [Zadig](https://zadig.akeo.ie), choose *Options → List All Devices*, select *Bulk-In, Interface (Interface 0)* (or *RTL2838UHIDIR*), choose **WinUSB** and click **Replace Driver**.
- **macOS and Chromebooks:** nothing to set up.
- **Linux:** stop the TV driver from claiming the stick, and give your user access to it:
  ```sh
  echo 'blacklist dvb_usb_rtl28xxu' | sudo tee /etc/modprobe.d/rtl-sdr-blacklist.conf
  sudo modprobe -r rtl2832_sdr dvb_usb_rtl28xxu        # or reboot
  echo 'SUBSYSTEM=="usb", ATTRS{idVendor}=="0bda", ATTRS{idProduct}=="2838", MODE="0666"' | sudo tee /etc/udev/rules.d/20-rtlsdr.rules
  sudo udevadm control --reload-rules && sudo udevadm trigger
  ```
  Then unplug the stick and plug it back in. With Snap Chromium on Ubuntu, also run `sudo snap connect chromium:raw-usb`.

Only one program can use the stick at a time, so close SDR#, SDR++, gqrx or rtl_tcp first.

### What it runs on

- **Any recent laptop or desktop** (Windows, Mac, Linux or a Chromebook) with Chrome or Edge: everything works, with room to spare.
- **Raspberry Pi 5** (4 GB or more) with a screen of at least 1280 × 800 (typically 10 inches or larger): the recommended minimum for everything to work comfortably. (Reports from Pi 5 owners are welcome.)
- **Raspberry Pi 4:** works, with **Low-power mode** on. AM, SSB, CW, FM, DAB and short-wave DRM all play; DRM+ is at the Pi 4's limit and still drops out now and then. Plug the stick in before opening OFFgrid-SDR. The **[Raspberry Pi setup guide](raspberry-pi-setup.md)** goes through it step by step.
- **Smaller screens** (1024 × 600, say) work, but it's tight: the slim console (**C**) and hiding the side panel (**P**) give the spectrum more room.

---

## Using an SDRplay RSP (through SDRconnect)

OFFgrid-SDR works with an **RTL-SDR stick** by default, but it can also use an **SDRplay RSP** through SDRplay's **SDRconnect**, on the same computer or another on your network (a Raspberry Pi in the shed, say). This also works in **Firefox and Safari**, which can't use a USB stick.

**Setting up:** SDRconnect must already be running on the RSP's computer, with its WebSocket API on port 5454. Then, in OFFgrid-SDR, choose **SDRconnect** in *Settings → Device*, enter its address, press **Test**, then **Power on**.

**Your chosen device first, then the other one.** At every Power on, the device chosen in *Settings → Device* is tried first, and the other is tried only if it isn't there:
- **With the stick chosen,** the browser's stick window opens first. Close it without choosing a stick, and SDRconnect is tried.
- **With SDRconnect chosen,** it has a couple of seconds to answer, then the stick is used.

The other device stands in only until Power off; your choice never changes by itself.

**Each device remembers its own RF gain for each band.** The gain means dB on a stick but the RSP's LNA steps through SDRconnect, so each keeps its own.

**RSP models:**
- **RSP1A and RSP1B** need nothing more.
- **The RSPdx** switches antennas by frequency (A from 30 MHz up, B below, by default; Antenna C works up to 200 MHz).
- **The RSPduo** uses its first tuner.

**The network:**
- **Test** checks that SDRconnect answers, lists the RSP's antenna ports, and measures whether your network **keeps up**, **only just** keeps up, or is **too slow** for the full stream.
- **The full stream at 2 MHz needs about 8.2 MB/s** (66 Mbit/s), continuously. **DAB needs it without a break**, so a cable at both ends is best. On Wi-Fi, a brief stall can make SDRconnect drop a little data, which DAB hears as a split-second cut. OFFgrid-SDR keeps a half-second reserve on DAB to ride out the network's ups and downs.
- **Lite mode** (the **LITE** key under the frequency, or *Settings → Device*) is for a slow network. SDRconnect sends its own sound and spectrum, about **0.2 MB/s**. The speaker, the audio decoders, the spectrum, the waterfall and the Signal Monitor's measurements all carry on. **DAB, DRM, AIS, VDL2, ADS-B and ISM** need the full stream: choosing one of them pauses Lite mode, and leaving it brings Lite mode back.
- **Wide views** of 6, 8 and 10 MHz come straight from the RSP, using the **span key** beside LITE. In full mode they need 24, 32 and 40 MB/s (wired gigabit for 10 MHz). DAB always uses 2 MHz and ADS-B 6 MHz, so the span key is greyed out on them.

**A Raspberry Pi as the SDRconnect server** works well. Use **Raspberry Pi OS Lite**, especially on a 1 GB Pi, since with a desktop it runs short of memory.

**The full guide, [SDRconnect.md](SDRconnect.md),** covers installing SDRconnect, running the headless server as a service that starts at boot (with a Raspberry Pi example), the firewall, the RSP models, how the RSP's two gains are handled, and troubleshooting.

---

## Using an RTL-SDR stick on another computer (rtl_tcp)

An RTL-SDR stick plugged into another computer on your network, a Raspberry Pi say, can be used as if it were plugged in here, through **rtl_tcp**, the stick's own network server. A web page can't talk to rtl_tcp directly, so **websockify** runs beside it and passes its data through unchanged. Like SDRconnect, this also works in **Firefox and Safari**.

On a Raspberry Pi or other Linux computer with the stick, install them once:

```sh
sudo apt install -y rtl-sdr websockify
```

and start them (the first line it prints is that computer's address on your network):

```sh
hostname -I; rtl_tcp -a 127.0.0.1 -p 1234 & websockify 1235 127.0.0.1:1234
```

Then, in OFFgrid-SDR, choose **rtl_tcp** in *Settings → Device*, enter that address, press **Test**, then **Power on**. Both commands are also shown there, with **Copy** keys.

- **Test** says which stick it found and whether your network **keeps up**, or, if it can't connect, what's wrong (the computer not answering, websockify or rtl_tcp not running, or rtl_tcp's own port typed instead of websockify's).
- **The network:** the stick sends about **4.1 MB/s** (33 Mbit/s) at 2.048 MHz, continuously. A cable is best; Wi-Fi works if it's strong.
- **An RTL-SDR Blog V4** needs the RTL-SDR Blog driver's rtl_tcp for HF. The ordinary one from `apt` doesn't know the V4.
- **An RTL-SDR Blog V4L** needs an rtl_tcp new enough to know it, and through rtl_tcp it looks like an ordinary R820T stick: set *Settings → Device → Direct sampling* to **Off** for it.
- **If rtl_tcp says `usb_claim_interface error -6`,** Linux's TV driver has the stick: see the guide.
- **Each stick keeps its own RF gain for each band,** and the address (with the last five that worked) is kept and goes into backups.
- **No password:** anyone on your network can use the stick, so don't open its port to the internet.

**The full guide, [RTL-TCP.md](RTL-TCP.md),** covers starting both at boot, the V4 driver, two sticks on one computer, Windows and macOS, a slow network, and troubleshooting.

---

## Decoders

- **DAB and DAB+:** the multiplex's name and stations to pick from, with the sound of either kind (DAB+ in HE-AAC, DAB in MP2, at any bit rate). For each station it shows the format, bit rate, programme type, "now playing" text, and logo or SlideShow pictures where the multiplex sends them. Your last station on each multiplex is remembered.
- **DRM** digital radio, on long, medium and short wave:
  - sound in AAC and xHE-AAC;
  - the station's name, language, text message, SlideShow pictures and **Journaline** news pages;
  - **a choice between a station's services**, as All India Radio's stations carry: up to four, such as two programmes and a news service, remembered for each station.
- **DRM+** (DRM in the VHF bands, the FM band among them), with the same DRM key: **its sound**, in xHE-AAC or AAC, on 4-QAM or 16-QAM, and the station's name, settings and services, station text, SlideShow pictures and Journaline pages. Checked on off-air recordings of real DRM+ stations in St Petersburg, Brazil and from a BBC trial.
- **AM stereo (C-QUAM)**, found by itself in AM and SAM, back to mono when fading scrambles it.
- **SAME weather alerts** on the US and Canadian weather radio: the event, the counties, who sent it and how long it lasts, with the 1050 Hz alert tone noted.
- **RDS** on FM: station name, programme type (RBDS types in the Americas), RadioText and clock, and the station's other frequencies to click and tune to.
- **Morse (CW)**, 4 to 60 words per minute, and **RTTY**, each finding the speed, shift and mark/space by itself.
- **NAVTEX** maritime safety messages, and **DSC** ships' calls (distress in red).
- **FT8 and FT4,** with each station's country, distance and bearing, CQ filtering and sorting, and **deeper decoding** that finds weaker stations hidden under strong ones.
- **WSPR** beacons down to about −28 dB, correcting a clock a minute or so out.
- **Time signals** from CHU, WWV, WWVH or RWM, and on long wave from MSF, DCF77, WWVB and JJY, with **Find a time station** and **Clock details**. **Heard** and **Band survey** show who you can hear and which bands are open.
- **APRS** positions, weather and messages, and **AIS** ships on both channels at once, each with distance and bearing.
- **ADS-B** aircraft on 1090 MHz: call sign, country, height, speed and track, with distance and bearing, in a list and on the map with their tracks, and emergency squawks in red.
- **ISM sensors** on 433, 868, 915 and 315 MHz (by region), a whole band at once: weather stations, wireless thermometers, tyre pressure sensors, home energy monitors, oil tank gauges (with the tank's level over time), alarm sensors, doorbells and remotes, each with its readings and history (rtl_433's formats).
- **Utility meters:** Wireless M-Bus water, heat, gas and electricity meters on 868 MHz (encrypted ones read with their key), and Itron ERT and Neptune R900 meters on 915 MHz.
- **Radiosondes:** every Vaisala RS41 weather balloon in view, with its height, climb, temperature, track and a guess at where it will land.
- **HFDL** aircraft datalink on HF: ground stations, aircraft logons, position reports and ACARS messages from every channel in view. **Undecoded** shows the bits of the signals it can't read yet, and any transmission can be saved as an rtl_433 `.cu8` file.
- **VDL2** aircraft datalink, every channel in view at once, with ACARS messages in full and each aircraft's country.
- **ACARS** aircraft messages.
- **Every decoder's results in a list** to sort, filter and open (by station, vessel, aircraft or sensor), and **an offline map** for APRS, AIS, ACARS, VDL2 and ADS-B, with aircraft positions read from their reports.
- **SSTV** pictures (Martin, Scottie, PD).
- **PSK31/63/125** and **Hellschreiber**.
- **Weather fax** charts, saved as PNG.

**DAB+**, with the multiplex's stations to choose from:

![DAB+ in OFFgrid-SDR](screenshots/DAB.png)

**DRM**, 2 audio streams with a Journaline text service to choose from:

![DRM in OFFgrid-SDR](screenshots/MULTISTREAM-DRM.png)

---

## Known limitations

- **Browsers:** a USB stick needs WebUSB, which only Chromium-based browsers have (Chrome, Edge, Opera and so on). Firefox and Safari can run demo mode, or use an SDRplay RSP through SDRconnect.
- **One program at a time** can use the stick.
- **Tuners:** R820T, R820T2, R828D (RTL-SDR Blog V4) and R828S (RTL-SDR Blog V4L) sticks only. Older E4000, FC0012, FC0013 and FC2580 sticks won't work.
- **SDRplay RSPs (through SDRconnect):**
  - **SDRconnect must be running** on the RSP's computer, with its WebSocket API on (port 5454).
  - **No bias-tee control:** SDRconnect's API (version 1.0.3) has none. Switch it on in SDRconnect, or in an SDRconnect profile that OFFgrid-SDR applies when connecting.
  - **The RSPduo** uses its first tuner only.
  - **Open OFFgrid-SDR from a file or an `http://` address:** a page served over `https://` can't connect to SDRconnect.
  - **Retuning goes over the network,** so Seek, Scan and the band survey are slower than with a stick.
  - **DAB on Wi-Fi** can still cut out for a split second now and then, when SDRconnect drops data during a network stall. A cable at both ends is the cure.
  - **SDRconnect 1.0.6 or later** is needed (1.0.10 still reports its API as 1.0.3).
- **DRM** needs a good signal: about 10 dB for 16-QAM and 16 dB for 64-QAM. Below that, the settings are read but not the name or sound. The few stations using unequal protection or hierarchical modulation aren't decoded yet.
- **DRM+** has been checked on three real transmitters so far (St Petersburg, a BBC trial and Brazil's trial: 4-QAM and 16-QAM, long interleaving, xHE-AAC and AAC). Short interleaving follows the standard and works on the demo, but hasn't met a real station yet; stations using unequal protection aren't decoded yet. Recordings of other DRM+ stations are welcome. On a Raspberry Pi 4, DRM+ is at the Pi's limit and drops out now and then.
- **ISM sensors:** 66 of rtl_433's 300 or so decoders are ported so far (some read several makes), the commonest weather stations, thermometers, tyre sensors and remotes. Others are listed under **Undecoded** with their bits: a saved `.cu8` transmission or the diagnostics file lets a format be added. Car keys are never read.
- **Radiosondes:** only the Vaisala RS41 is read so far; Graw DFM, Meteomodem M10/M20, iMet and Lockheed LMS6 sondes aren't yet.
- **HFDL** is built to the standard and tested on the demo's signals, but **hasn't met a real HFDL station yet**: an I/Q recording of one would be welcome.
- **Utility meters:** an encrypted meter needs its key, from your utility.
- **ADS-B through SDRconnect** runs the RSP at 6 MHz, 24 MB/s, so it needs SDRconnect on the same computer or a wired link; turning off SDRconnect's own AGC may help. With a stick, a 1090 MHz aerial makes a big difference.
- **AM stereo** is C-QUAM, the system nearly all AM stereo stations used. It has been tested on the demo's stations; reports from real C-QUAM stations are welcome.
- **SAME alerts** name US counties; Canada's location codes are shown as numbers.
- **DAB** needs a good signal: about 8 dB for the sound, while the station list comes through down to about 3 dB. An outdoor or loft aerial helps a great deal. Logos and pictures appear only where the multiplex broadcasts them, and other DAB data services aren't shown.
- **RTL-SDR Blog V4 near 28.8 MHz:** the stick's own 28.8 MHz clock shows as a spike there. On **10 m**, the trial setting *Settings → Device → RTL-SDR Blog V4 on 10 m* tunes the stick just above it, leaving out most of the spike.
- **The Signal Monitor** watches only what's in the radio's present view (2 MHz with a stick, up to 10 MHz with an RSP). Its clips are kept in memory and lost when the page closes, so save the ones you want to keep.
- **Waterfall replay** uses memory (about 123 MB for 30 seconds), so it's off by default.
- **AUTO** judges a couple of seconds of signal, so it can be wrong on very weak signals: choose the mode yourself if something sounds wrong.
- **FT8 and FT4** reach slightly less deep than WSJT-X on a single weak station.
- **Time signals:** MSF, DCF77, WWVB and JJY need a stick or RSP that hears below 100 kHz (an ordinary stick hears little there; an SDRplay RSP does), and a web page can't set the computer's own clock (**Clock details** shows how).
- **Weather fax:** the US National Weather Service has proposed closing its HF radiofax stations towards the end of 2026. They're marked in the station list.
- **Smaller points:**
  - Morse may miss the first letter while locking on.
  - The sound runs about 0.2 s behind the waterfall, and Bluetooth adds more.
  - Reception is weaker below about 500 kHz.
  - With a stick, Panorama looks at one slice at a time.
  - On direct-sampling sticks, the RF gain has no effect on shortwave.
- **Background tabs:** OFFgrid-SDR keeps playing in a background tab, but if Chrome's Memory Saver puts the tab to sleep, everything stops. Add OFFgrid-SDR to *Always keep these sites active*.
- **Audio extensions** need *Allow access to file URLs* (in `chrome://extensions`) when OFFgrid-SDR is opened as a file.
- **Slower computers:** use **Low-power mode**; a very old or cheap machine may still struggle. See **What it runs on**, above.

---

<p>
  <img src="https://hits.sh/github.com/diddy-boy/OFFgrid-SDR.svg?style=for-the-badge" alt="Visit count" height="35">
  visits and counting!
</p>

## Support

OFFgrid-SDR is free. If it's useful to you, you can [**buy me a coffee**](https://buymeacoffee.com/billynomates1974). ☕

Found a bug, or have an idea? [**Open an issue**](https://github.com/diddy-boy/OFFgrid-SDR/issues/new) (the **Report a problem** button in the app's help panel goes there too).

---

## Thanks and credits

**Thanks** to everyone who has tested OFFgrid-SDR and reported problems, especially:
- **Venkatesh** in India, whose report led to choosing between a DRM station's services;
- the Brazilian user who pointed out Brazil's 80-channel CB band;
- **Bear**, whose question about his group's 40 m SSTV net led to the USB / LSB choice for SSTV, and to SSTV for weak, noisy signals;
- **Rednaz** in Brazil, whose careful testing on a battery-powered Raspberry Pi 4 made OFFgrid-SDR work on it, DRM and DAB sound included, and who wrote the [Raspberry Pi setup guide](raspberry-pi-setup.md);
- **Jan van Katwijk**, whose off-air recordings from St Petersburg, a BBC trial and Brazil's trial let DRM+ play real stations for the first time;
- **zest0618-glitch**, who tested the RTL-SDR Blog V4L;
- **Alessandro, IK4PKL**, whose request led to ADS-B, and who tested it on his RSP1B.

OFFgrid-SDR is built on the work of others:

- [**@jtarrio/webrtlsdr**](https://github.com/jtarrio/webrtlsdr) by Jacobo Tarrío: the WebUSB driver for the RTL2832U and its tuners, including the RTL-SDR Blog V4's HF upconverter. Apache License 2.0. Several of OFFgrid-SDR's fixes to it have since been taken into the original: many thanks to Jacobo for his help.
- [**@jtarrio/signals**](https://github.com/jtarrio/signals) by Jacobo Tarrío: the signal processing, including the FFT, filters, and the FM, AM, SAM, SSB and CW demodulators. Apache License 2.0.
- **Google Radio Receiver**, the original Chrome app these libraries grew from.
- [**Osmocom rtl-sdr**](https://osmocom.org/projects/rtl-sdr), for working out how to use these USB TV sticks as software-defined radios.
- [**RTL-SDR Blog**](https://www.rtl-sdr.com), for the V4 hardware and their open-source driver work.
- [**Natural Earth**](https://www.naturalearthdata.com): the map's coastlines and country borders (1:50 million, public domain), simplified and built in so the map works offline.
- [**FAAD2**](https://github.com/knik0/faad2) by M. Bakker, Nero AG, Ahead Software AG and contributors: the AAC decoder that plays DRM's and DAB+'s sound, built in with its DRM support and one small change so that it also decodes DAB+. GPL 2 or later. Its exact source, the change and the build script are in the `licenses/faad2` folder.
- [**libxaac**](https://github.com/ittiam-systems/libxaac) by Ittiam Systems, part of the Android Open Source Project: the xHE-AAC decoder for DRM, built in unmodified with OFFgrid-SDR's small wrapper. Apache License 2.0. Its exact source and build script are in the `licenses/libxaac` folder.
- [**pl_mpeg**](https://github.com/phoboslab/pl_mpeg) by Dominic Szablewski, whose MP2 decoder (based on kjmp2 by Martin J. Fiedler) plays the original DAB's sound, with three small changes for DAB. MIT License. Its modified source, the changes and the build script are in the `licenses/pl_mpeg` folder.
- [**welle.io**](https://github.com/AlbrechtL/welle.io) by Albrecht Lohofener and contributors: OFFgrid-SDR's DAB receiver uses its tables, from the DAB standard (ETSI EN 300 401), and follows its methods. GPL 2 or later.
- [**Dream**](https://github.com/Drm-tools/dream), the open-source DRM receiver by Volker Fischer (Technische Universität Darmstadt) and contributors: OFFgrid-SDR's DRM receiver uses Dream's tables and follows its methods, from the DRM standard (ETSI ES 201 980). GPL 2 or later.
- [**libdrmplus**](https://github.com/Opendigitalradio/qt-drmplus) by OpenDigitalRadio: OFFgrid-SDR's DRM+ (mode E) receiver uses its pilot and reference tables, and was checked against it as an independent receiver. LGPL 2.1 or later.
- [**sstv.org.uk**](https://sstv.org.uk/docs/drm/modes/e/), whose published DRM mode E sample, from an independent transmitter, was the signal the DRM+ receiver was first checked on.
- **Jan van Katwijk**'s off-air recordings: Avtoradio and Comedy Radio (St Petersburg, 2019), a BBC trial (2011) and Brazil's trial (Brasília, 2012), the real DRM+ stations whose sound OFFgrid-SDR was checked on.
- The **SAME** alert format follows the published US rules (47 CFR 11.31) and the National Weather Service's directive. County names are from the **US Census Bureau**'s FIPS codes, as kept in [**kjhealy/fips-codes**](https://github.com/kjhealy/fips-codes).
- **Fraunhofer IIS**'s reference Journaline decoder (in Dream's source, GPL 2 or later), which OFFgrid-SDR's own Journaline decoder follows.
- The demo's DRM jingle is an original tune written for OFFgrid-SDR, encoded once with [**FAAC**](https://github.com/knik0/faac)'s DRM encoder, its xHE-AAC and DAB+ versions with libxaac's encoder, and its MP2 version with [FFmpeg](https://ffmpeg.org). None of these encoders is in OFFgrid-SDR: only what they made.
- [**ft8_lib**](https://github.com/kgoba/ft8_lib) by Kārlis Goba: the FT8 and FT4 tables, error correction, message formats and decoding method that OFFgrid-SDR's decoders follow. MIT License. FT8 and FT4 were created by **Joe Taylor, K1JT**, and **Steve Franke, K9AN** ([WSJT-X](https://wsjt.sourceforge.io)), and taking decoded stations out of the signal to find weaker ones follows WSJT-X's method.
- **WSPR** was created by **Joe Taylor, K1JT**. OFFgrid-SDR's WSPR decoder follows the published protocol, checked against the encoder in [**WsprryPi**](https://github.com/JamesP6000/WsprryPi).
- [**acarsdec**](https://github.com/TLeconte/acarsdec) by Thierry Leconte, whose method of demodulating ACARS OFFgrid-SDR's own decoder follows.
- [**dumpvdl2**](https://github.com/szpajder/dumpvdl2) by Tomasz Lemiech, and its [**libacars**](https://github.com/szpajder/libacars): OFFgrid-SDR's own VDL2 decoder follows the VDL Mode 2 standard, with dumpvdl2 as the reference it was checked against on a real recording. No dumpvdl2 code is used.
- [**dumphfdl**](https://github.com/szpajder/dumphfdl) by Tomasz Lemiech: OFFgrid-SDR's HFDL receiver follows its framing (the preamble, frame kinds, descrambler, deinterleaver and code) and reads the PDUs as it does; its ground station table is dumphfdl's. GPL 3 or later.
- [**RS**](https://github.com/rs1729/RS) by rs1729 (Zilog80), the radiosonde decoders: OFFgrid-SDR's RS41 receiver reads the frame as its rs41mod does (the scrambling, the Reed-Solomon layout, the sub-frames and the temperature from the calibration). GPL 3.
- **SDRplay**'s published *SDRconnect WebSocket API* specification, which OFFgrid-SDR's network input follows. No SDRplay code is used.
- [**rtl_433**](https://github.com/merbanan/rtl_433) by Benjamin Larsson and its many contributors (Christian W. Zuckschwerdt, Tommy Vestermark and others): OFFgrid-SDR's ISM decoder is ported from its pulse detection, slicers, device formats and pulse analyser, and was tested against the recordings in [**rtl_433_tests**](https://github.com/merbanan/rtl_433_tests). The utility meters' formats (Wireless M-Bus, Itron ERT, Neptune R900) are ported from it too. GPL 2 or later. Its licence and a note on the port are in the `licenses/rtl_433` folder.
- **ADS-B** follows the published Mode S and ADS-B standards (ICAO Annex 10, RTCA DO-260), checked against the worked examples in **Junzi Sun**'s [*The 1090 MHz Riddle*](https://mode-s.org/decode/).
- **APRS** was created by **Bob Bruninga, WB4APR**. OFFgrid-SDR's APRS decoder follows the published AX.25 and APRS specifications, and the Mic-E format published by **TAPR**.
- **AIS** follows the ITU's published standard (ITU-R M.1371), checked against the examples in Eric S. Raymond's [**AIVDM/AIVDO protocol decoding**](https://gpsd.gitlab.io/gpsd/AIVDM.html) guide for gpsd.
- **PSK31** and its Varicode alphabet were created by **Peter Martinez, G3PLX**.
- The time-code formats are published by the **National Research Council Canada** (CHU) and **NIST** (WWV and WWVH). The WWV bit layout follows the [**NTP project**](https://www.ntp.org)'s WWV driver.
- Aircraft countries follow **ICAO's allocation of 24-bit aircraft addresses**, as listed by [**tar1090**](https://github.com/wiedehopf/tar1090). Callsign countries follow the **ITU's allocation of callsign prefixes**. Both tables are built in, so they work offline.
- [**lamejs**](https://github.com/zhuker/lamejs), the JavaScript port of the LAME MP3 encoder. LGPL.
- [**RNNoise**](https://github.com/xiph/rnnoise) by Jean-Marc Valin (Mozilla and the Xiph.Org Foundation), the neural network behind the AI voice cleaner (BSD licence), in the WebAssembly build [**@jitsi/rnnoise-wasm**](https://github.com/jitsi/rnnoise-wasm) by Jitsi (Apache License 2.0).
- Fonts, all under the SIL Open Font License:
  - [**IBM Plex Sans Condensed** and **IBM Plex Mono**](https://github.com/IBM/plex), designed by Mike Abbink with Bold Monday for IBM, packaged by [Fontsource](https://fontsource.org): the typefaces of the 3.0 design;
  - [**Barlow Semi Condensed**](https://github.com/jpt/barlow) and [**Share Tech Mono**](https://fonts.google.com/specimen/Share+Tech+Mono).
- [**esbuild**](https://esbuild.github.io), which bundles everything into a single file that runs offline.
- [**Zadig**](https://zadig.akeo.ie) by Pete Batard, for installing the WinUSB driver on Windows.
- [**Shortwave.Live**](https://shortwave.live), the schedule database the Identify menu's "Shortwave radio schedule" opens.
- Frequencies for the Mystery stations come from [**Priyom**](https://priyom.org).

**OFFgrid-SDR is free software**, under the [GNU General Public License, version 3](https://www.gnu.org/licenses/gpl-3.0.html) or (at your option) any later version: you may use, share and change it, and changed versions you share must stay under the same licence. See the `LICENSE` file. The licence texts for the parts it includes are in the `licenses` folder, along with the source and build scripts of the decoders built into it in compiled form, which the GPL asks to accompany them.
