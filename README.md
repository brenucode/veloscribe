<p align="center">
  <img src="assets/veloscribe-banner.svg" alt="VeloScribe" width="100%" />
</p>

<p align="center">
  <b>Turns a song into a piano MIDI.</b><br/>
  Drop an audio file, paste a link or hand it a piano tutorial, and you get a <code>.mid</code> ready for <a href="https://github.com/brenucode/velo-midiplayer">Velo</a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows-1c1c23?style=flat-square" />
  <img src="https://img.shields.io/badge/version-v0.4.0-c8ff4d?style=flat-square&labelColor=1c1c23" />
  <img src="https://img.shields.io/badge/license-Proprietary-1c1c23?style=flat-square" />
</p>

<p align="center">
  <a href="https://github.com/brenucode/veloscribe/releases/latest"><img src="https://img.shields.io/badge/⬇%20Download%20VeloScribe-c8ff4d?style=for-the-badge&labelColor=1c1c23" /></a>
</p>

A lot of songs people ask for in Velo have no MIDI anywhere. VeloScribe is for those. It listens to the song and writes down the notes, all on your own PC.

## New in 0.4.0

It tells you when it's done.

- The progress bar follows how long each step really takes, so 40% means you've waited about 40% of the time. It never goes backwards.
- When it finishes you get a chord, a flashing taskbar button and a Windows notification with the song's name. Any of them can be turned off. The notification idea came from The Bosnov Guy.
- Settings stay put after you close the app. Before this, every one of them went back to default on the next launch.
- Screen reading starts off now. It's more accurate but makes the wait about three times longer, so turn it on when a video is worth it.
- When it looks for a ready-made MIDI of the same song, it checks [velomidi.com](https://velomidi.com) first.

Older versions are [at the bottom](#earlier-releases).

## What it does

**It turns audio into a piano MIDI.** MP3, WAV, FLAC, or a link from YouTube, Spotify, SoundCloud, TikTok, Instagram and a lot more. The transcription runs on your PC, and your audio is never uploaded anywhere.

**It can read a piano tutorial off the screen.** If the video has notes falling onto a keyboard, VeloScribe reads them straight from the picture, and the two hands usually land on separate tracks. It still listens too, for how hard each note was hit and for anything an overlay covered. No keyboard in the video, it just listens. Turn it on in **Settings → Screen reading**.

**You hear it before you save it.** The result plays on a grand piano with a piano roll and an 88-key keyboard, and **Save to Velo** drops the `.mid` straight into Velo's queue.

**It makes letter sheets** for QWERTY pianos like Roblox and Virtual Piano, transposed so you can actually play them. Pick Faithful, Balanced or Easy, and it tells you how hard the result is.

**It finds songs that already exist.** If someone already made a MIDI of that song, VeloScribe shows it next to yours so you can compare.

## Install

Grab `VeloScribe-Setup-x.y.z.exe` from [Releases](https://github.com/brenucode/veloscribe/releases/latest) and run it. No admin needed, and it updates itself from then on.

You need Windows 10 or 11, 64-bit.

<details>
<summary><b>My antivirus says it's a virus</b></summary>
<br/>

It's a false positive. VeloScribe is new and unsigned, and antivirus tools don't trust a program nobody has seen yet.

Getting rid of the warning costs about US$300 a year for a certificate, and VeloScribe is free, so you get the warning instead. The transcription runs on your PC. Links need the internet to download the audio, and that's the only thing it goes online for, apart from the update check.

</details>

<details>
<summary><b>It won't open</b></summary>
<br/>

- *"Windows protected your PC"*: click **More info**, then **Run anyway**.
- Antivirus took a file: restore it from quarantine, add the VeloScribe folder as an exception and run the installer again.

</details>

<details>
<summary><b>Updating from 0.2 or older</b></summary>
<br/>

0.2 had no updater, so it can't know newer versions exist. Download the installer once and run it. It upgrades in place and keeps your settings.

</details>

## Earlier releases

<details>
<summary><b>v0.3.0 → v0.1.0</b></summary>

- **0.3.0** · reads piano tutorials off the screen, letter sheets, Instagram links, and VeloScribe updates itself.
- **0.2.0** · Spotify, SoundCloud and TikTok links.
- **0.1.0** · the first one. Audio and links to a piano MIDI, with a preview before you save.

</details>

## Without installing anything

The same transcription runs on [velomidi.com/transcribe](https://velomidi.com/transcribe) and through the bot on the VeloMIDI Discord.

## About the source

VeloScribe is closed source and free. There's no source to build here. This repo is the download page.

---

<sub>I'm <a href="https://github.com/brenucode">brenu</a>, and I make VeloScribe and <a href="https://github.com/brenucode/velo-midiplayer">Velo</a> in my spare time. Copyright © 2026 brenu, all rights reserved.<br/>
Transcription: <a href="https://github.com/Yujia-Yan/Transkun">Transkun</a> by Yujia Yan. Links: <a href="https://github.com/yt-dlp/yt-dlp">yt-dlp</a>. Preview piano: MusyngKite (<a href="https://github.com/gleitz/midi-js-soundfonts">midi-js-soundfonts</a>). The full list of licences ships with the app.</sub>
