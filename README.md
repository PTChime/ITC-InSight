<div align="center">

<img src="pictures/logo.png" width="88" alt="">

# ITC InSight

Railroad signals, live on your screen.

**[Download for Windows](../../releases/latest)** · **[Raspberry Pi and Linux](../../releases/latest)** · [What you need](#what-you-need) · [Get started](#get-started-on-windows) · [Questions](#questions)

</div>

![The Waysides page](pictures/waysides.png)

Plug in an RTL-SDR and see the signals, switches and base stations around you. You don’t need a channel list, InSight finds them by itself.

> [!CAUTION]
> **InSight is for hobby use only.** What it shows can be late, wrong or missing, so never rely on it for safety. You are responsible for how you use it, and for following the radio laws where you live.

## What you see

**Waysides.** Every signal and switch InSight hears, and what it shows right now. It works out by itself how each one sends, and you can give it a name and a milepost. To also keep what they showed before, turn on “Log signal changes” in Settings, Files.

**Bases.** Radio stations on a map, and when you last heard them.

![The Bases page](pictures/bases.png)

**Channels.** Which channels are busy near you, and how well you hear them.

![The Channels page](pictures/channels.png)

## What you need

- An RTL-SDR, a small USB radio
- An antenna for 220 MHz
- Windows 10 or 11, 64-bit, or a Raspberry Pi 4 or 5 with the 64-bit Raspberry Pi OS and its desktop, from late 2023 or newer
- A railroad nearby that uses ITC on 220 MHz

## Get started on Windows

1. Download the setup and open it.
2. Plug in your radio.
3. Let InSight scan for a minute. It finds the channels near you and starts.

Coming from ITCMon? Import your WIU files in Settings, Files, or copy your whole `wius` folder into `ITC InSight Data` in your Documents. Names and mileposts come along.

> [!NOTE]
> Windows may say it doesn’t know this program, deal with it. Only download InSight from this page.

## Get started on a Raspberry Pi

> [!WARNING]
> **This is a test version.** It has not been tested on a Raspberry Pi and not with a real radio. If you try it, please say how it went in a [discussion](../../discussions).

1. Download the file with `raspberry-pi` in its name.
2. Open a terminal in that folder and type `sudo apt install ./ITC-InSight-0.1-raspberry-pi.deb`
3. Plug in your radio and open InSight. It scans for a minute and starts.

On a PC with Debian or Ubuntu it works the same way, with the file that has `linux` in its name.

## Questions

**Which radios work?** RTL-SDR. SDRplay may work through a helper program, but <ins>nobody has tested it yet.</ins>

**Is there a version for Linux or Mac?** There’s a test version for the Raspberry Pi and for PCs with Debian 12 or Ubuntu 24.04 and newer. <ins>Nobody has tried it on a Raspberry Pi or with a real radio yet.</ins> There’s no Mac version.

**Can the radio be on a Raspberry Pi, and InSight on my PC?** Yes. Install `rtl-sdr` on the Pi and run `rtl_tcp -a 0.0.0.0`. In InSight, type the Pi’s address in Settings, Radio, Select. Only do this in your own network.

**Why do I only see a number for a signal or a railroad?** InSight doesn’t know that one yet. If you know it, add it to `railroads.json` in your `ITC InSight Data` folder. Share it in a [discussion](../../discussions), and it can come with the next version.

**Does it send anything about me?** No accounts, no ads, no tracking. The map loads its pictures from OpenStreetMap or the U.S. Geological Survey.

**Something wrong?** Open an [issue](../../issues). Say what happened, which radio you have, and your operating system. Photos would also be handy :)

**I have a question or an idea!** Start a [discussion](../../discussions).

## License

Free for hobby use, see the [license](LICENSE.txt).

ITC InSight is an independent project and is not affiliated with any railroad.
