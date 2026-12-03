# Introduction

An old laptop of mine (Acer Aspire E1-431) had been sitting in the dust for quite a while. Thinking it'd be wasteful to throw it away, I decided to look for ways to repurpose it. At first, I've tried making a Home NAS Server with it via OpenMediaVault, but nobody uses it in my house. Seeing that I have an old 32-inch TV that is unused, I decided to repurpose them into a Smart TV. 

Not only does it cost far less than buying a TV Box, it also comes with freedom of configuration that you can't get from those. *(Extra reason: That I want to be able to watch TV on my bedroom) so I repurposed it into a Smart TV Setup for me to use. The installation was a rather straightforward one, I mounted my TV to the wall using a bracket, and connected HDMI to my laptop that has already been preconfigured.*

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
This was mostly a passion project. I've had an old laptop with me for a long time, and I just can't afford to get rid of it. There's something about throwing out old hardware that made me really upset. While they can still be used, why not make use of them? And so I strive to look for ways to save old hardware from going into the E-Waste bin so here I am with this project.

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
* **Taking Off Battery =>** Straightforward, but very much needed. Since this setup remains permanent on my desk, I decided to run it purely on AC Power. You don't need to worry about this if your laptop has a built in battery charge limit feature, but this old laptop one. What I did was discharging it to 50% and then take it off to store. Keeping it at 100% all the time can risk swelling and degrading the battery. (Note: Debian has many safety features for sudden shutdowns, and the risk of data loss and corruption is much preferable than having a fire hazard)
* **Auto-Login =>** Configured auto-login directly into the Plasma Bigscreen session so no keyboard or mouse is needed after powering on.
* **Lid-Closed Operation =>** I've modified `/etc/systemd/logind.conf` (`HandleLidSwitch=ignore`) so the laptop stays awake even with the lid closed.
* **HDMI Setup =>** I've set HDMI video/audio output as the default PipeWire/PulseAudio on startup.
* **Power Saving Measures =>** To reduce electricity output, I've set power-profiles-daemon to power-saver. Then changed the display mode to "External Only" to reduce extra power drain from the laptop's display. As well as configuring an idle timeout on the 1TB HDD to reduce noise and drive wear.

## Results & Takeaways
* - Surprisingly, despite using a rather ancient CPU and limited RAM, this setup ran incredibly smooth. It is almost lag-free even after startup! Kodi, Browser, and YouTube all works well with minimum lag. Running videos also
* - After configuring everything, the laptop felt and ran a lot like usual smart TV. The remote did require getting used to, but the built in complete keyboard, touchpad, and backlight made it comfortable to use. Just make sure to get one with a dongle, because older hardware tend to be quite terrible with Bluetooth, or not even have them at all.
* - Repurposing the laptop not only cost less, but allowed me to learn new skills along the way, reduce E-Waste, have extra freedom

## Final Note
* This was 100% worth it. If you have an old laptop, and a little bit of free time, you should try making this setup! It doesn't have to be Debian as well, most distros should work perfectly even with this setup, given they support KDE Plasma and Plasma Bigscreen.
