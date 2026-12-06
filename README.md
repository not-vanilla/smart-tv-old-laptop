# Introduction

An old laptop of mine (Acer Aspire E1-431) had been sitting around collecting dust for quite a while. Thinking it would be wasteful to throw it away, I decided to look for ways to repurpose it. At first, I tried making a Home NAS Server with it via OpenMediaVault, but nobody in my house used it. Seeing that I also had an old, unused 32-inch TV, I decided to repurpose both into a Smart TV.

Not only does this cost far less than buying a TV Box, but it also comes with the freedom of configuration that you can't get from those. The installation was rather straightforward. I mounted my TV to the wall using a bracket and connected it via HDMI to my laptop, which had already been preconfigured. *(Extra reason: I also wanted to be able to watch TV in my bedroom.)*

## Quick Demos

### TV Desktop Interface
https://github.com/user-attachments/assets/13f5f4a9-e935-4916-8c43-809b98c69f42

### Kodi Showcase
https://github.com/user-attachments/assets/0f8d883a-ca2f-4a21-b4de-12c9c0056321

### FreeTube Showcase
https://github.com/user-attachments/assets/86356877-4f18-4efe-aa4c-e2725a5d6c05

### Laptop Screen Showcase
https://github.com/user-attachments/assets/c8d446ce-56c7-4e7f-9467-2f39f86272c6

### Full Setup Photo
<img width="4080" height="3060" alt="image" src="https://github.com/user-attachments/assets/d47b2b63-a861-45a5-b90f-f1deb5454ca3" />

## Why Did I Build This? (Background)

This was mostly a passion project. I've had this old laptop for a long time, and I just can't bring myself to get rid of it. There's something about throwing out old hardware that makes me really upset. If it can still be used, why not make use of it? And so, I strive to look for ways to save old hardware from ending up in the E-Waste bin. Here I am with this project.

## Hardware Used

* **Laptop:** Acer Aspire E1-431
  * **CPU:** Intel Celeron B820 @ 1.70 GHz
  * **RAM:** 4GB DDR3 (Dual-Channel, 1333 MT/s)
  * **Storage:** 1.28TB Total (256GB SATA SSD + 1TB HDD via optical bay caddy)
* **Display:** Samsung 32" TV (UA32EH4003M, 1366×768 native resolution)
* **Remote:** Taffware i8 2.4GHz Wireless Mini Keyboard

## Software Stack

* **OS:** [Debian Sid](https://debian.org) -> [How to Install Debian Sid](https://www.wikihow.com/Install-Debian-sid)
* **Desktop Environment:** [KDE Plasma Bigscreen](https://plasma-bigscreen.org) 6.7.4
* **Media Center:** [Kodi](https://kodi.tv)
* **Streaming & Web Clients:** [FreeTube](https://freetubeapp.io) / [Red](https://flathub.org/en/apps/com.ktechpit.red), [Helium](https://helium.computer), [Vacuumflix](https://github.com/yasiraj/Vacuumflix), [Spotify](https://spotify.com) / [Spotifast](https://spotifast.rocks)

## Key Configurations

* **Taking Off the Battery =>** Straightforward, but very much needed. Since this setup remains permanently on my desk, I decided to run it purely on AC power. You don't need to worry about this if your laptop has a built-in battery charge limit feature, but this old laptop doesn't. What I did was discharge it to 50% and then take it out for storage. Keeping it at 100% all the time can risk battery swelling and degradation. (Note: Debian has many safety features to handle sudden shutdowns, and the risk of data loss and corruption is much more preferable to having a fire hazard.)
* **Auto-Login =>** Configured auto-login directly into the Plasma Bigscreen session so no keyboard or mouse is needed after powering on.
* **Lid-Closed Operation =>** I've modified `/etc/systemd/logind.conf` (`HandleLidSwitch=ignore`) so the laptop stays awake even with the lid closed.
* **HDMI Setup =>** I've set HDMI video/audio output as the default PipeWire/PulseAudio output on startup.
* **Power Saving Measures =>** To reduce electricity consumption, I've set power-profiles-daemon to power-saver. I then changed the display mode to "External Only" to reduce extra power drain from the laptop's display. I also configured an idle timeout for the 1TB HDD to reduce noise and drive wear.

## Results

* Surprisingly, despite using a rather ancient CPU and limited RAM, this setup runs incredibly smoothly. It is almost lag-free, even after startup! Kodi, browsers, and YouTube all work well with minimal lag.
* After configuring everything, the laptop felt and functioned a lot like a regular Smart TV. The remote did require some getting used to, but its built-in full keyboard, touchpad, and backlight made it comfortable to use. Just make sure to get one with a dongle, because older hardware tends to be quite terrible with Bluetooth, or may not even support it at all.
* Repurposing the laptop not only cost less but also allowed me to learn new skills along the way, reduce E-Waste, and have extra freedom in configuring my setup.

## Final Note

This was 100% worth it. If you have an old laptop and a little bit of free time, you should try making this setup! It doesn't have to be Debian, either. Most distros should work perfectly with this setup, provided they support KDE Plasma and Plasma Bigscreen.
