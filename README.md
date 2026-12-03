# Introduction (With Quick Demo)
An old laptop of mine has been sitting in the dust for quite a while. It is an Acer Aspire E1-431

Desktop Demo:
https://github.com/user-attachments/assets/13f5f4a9-e935-4916-8c43-809b98c69f42

Kodi Showcase:
https://github.com/user-attachments/assets/0f8d883a-ca2f-4a21-b4de-12c9c0056321

FreeTube Showcase:
https://github.com/user-attachments/assets/86356877-4f18-4efe-aa4c-e2725a5d6c05

Laptop Screen Showcase:
https://github.com/user-attachments/assets/c8d446ce-56c7-4e7f-9467-2f39f86272c6

## Why did I build this? (Background)
This was mostly a passion project. I've had an old laptop with me for a long time, and I just can't afford to get rid of it. There's something about throwing out old hardware that made me really upset. While they can still be used, why not make use of them? And so I strive to look for ways to save old hardware from going into the E-Waste bin so here I am with this project.

So, I looked for ways to repurpose it. I tried making a Home NAS Server with it via OpenMediaVault, but nobody uses it in my house, so I decided to repurpose it into a Smart TV. Not only does it cost far less than buying a TV Box, it also comes with freedom of configuration that you can't get from those. (Extra reason: That I want to be able to watch TV while laying on my bed)

# Hardware Used
* **Laptop:** Acer Aspire E1-431
  * **CPU:** Intel Celeron B820 @ 1.70 GHz
  * **RAM:** 4GB DDR3 (Dual-Channel, 1333 MT/s)
  * **Storage:** 1.28TB Total (256GB SATA SSD + 1TB HDD via optical bay caddy)
* **Display:** Samsung 32" TV (`UA32EH4003M`, 1366×768 native resolution)
* **Remote:** Taffware i8 2.4GHz Wireless Mini Keyboard

## Software Stack
* **OS:** Debian Sid
* **Desktop:** Plasma Bigscreen 6.7.4
* **Media Center:** Kodi
* **Extra Clients:** FreeTube/Red, Helium, Vacuumflix, Spotify/Spotifast

## Key System Configurations
* **Boot-to-TV Experience:** Configured auto-login directly into the Plasma Bigscreen session, so no keyboard or mouse is needed after power on.
* **Awake with Lid Close:** Modified `/etc/systemd/logind.conf` (`HandleLidSwitch=ignore`) so the laptop stays awake and runs cleanly with the lid closed.
* **Audio Routing:** Set HDMI audio output as the default PulseAudio/PipeWire sink on startup.
* **Remote Keymapping:** Mapped wireless remote buttons for smooth D-pad navigation, back actions, and volume control.
