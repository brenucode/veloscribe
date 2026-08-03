<p align="center">
  <img src="assets/veloscribe-banner.svg" alt="VeloScribe" width="100%" />
</p>

<p align="center">
  <strong>Turn any song — or any piano tutorial video — into a playable MIDI.</strong><br/>
  Drop a file, paste a link, or hand it a tutorial video; VeloScribe turns it into a clean <code>.mid</code> for <a href="https://github.com/brenucode/velo-midiplayer">Velo</a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11-1c1c23?style=flat-square" />
  <img src="https://img.shields.io/badge/version-v0.3-c8ff4d?style=flat-square&labelColor=1c1c23" />
  <img src="https://img.shields.io/badge/runs-100%25%20offline-c8ff4d?style=flat-square&labelColor=1c1c23" />
  <img src="https://img.shields.io/badge/made%20by-brenu-1c1c23?style=flat-square" />
</p>

<p align="center">
  <a href="https://github.com/brenucode/veloscribe/releases/latest"><img src="https://img.shields.io/badge/⬇%20Download%20VeloScribe-c8ff4d?style=for-the-badge&labelColor=1c1c23" /></a>
</p>

---

> ## ⚠️ "My antivirus says it's a virus!" — It isn't. Please read this first.
>
> VeloScribe is a **brand-new, unsigned app**, so Windows SmartScreen and some antivirus tools flag it as "unknown" and may warn you or quarantine a file. **This is a false positive** — a standard precaution for any new program that hasn't built up reputation yet, not a sign of actual malware.
>
> **Why isn't it signed?** Removing the warning requires a **code-signing certificate that costs around US$300 per year**. For a free, solo-made tool that isn't worth it (yet) — so you get the warning instead.
>
> **What to do:**
> - **"Windows protected your PC"** → click **More info → Run anyway**.
> - **Antivirus removed/blocked a file?** → restore it from quarantine and add the VeloScribe folder as an exception, then reinstall.
> - Peace of mind: VeloScribe transcribes your audio **100% on your own machine** — nothing is ever uploaded.

## 🎬 New in v0.3 — it can *watch* a piano tutorial

Hand VeloScribe a tutorial video and it **reads the falling notes straight off
the screen**, instead of guessing them from the sound.

That difference is real. Transcribing audio means working out by ear which notes
are inside a chord, and quiet or buried ones get lost. The screen has no such
problem — a bar is either there or it is not. So you get **exact pitch, exact
timing**, and since the two hands are usually different colours, **each hand
lands on its own track**.

**What you have to do: nothing.** Drop a video in, or paste a link. VeloScribe
looks at it, finds the keyboard, and reads it. If there is no keyboard on screen
— a normal music video, a live performance — it just listens, exactly like
before.

### It listens as well, and that is why it takes longer

When VeloScribe reads a video it **also runs the full listening pass**, then
merges the two. The screen gives the notes; the sound gives **how hard each note
was struck** and **any note an overlay was covering**. The result tells you how
much the two readings agreed.

That is two passes over the same file, so **a video takes roughly three times as
long as plain audio**.

### 🔇 Only care about audio? Turn it off

If you mostly convert songs rather than tutorials — or you simply want it fast —
open **Settings → Screen reading** and switch it off. VeloScribe will then only
ever listen, which is quicker, and it will not even download the picture half of
a link.

You can always tell which mode you are in: with screen reading on, the
**Convert** tab shows a **"Screen reading on"** badge in the corner.

**Also new:** letter sheets for QWERTY pianos (transposed to be playable, with a
difficulty rating) · Instagram links · and VeloScribe now **updates itself** —
no more finding out months later that a new version exists.

## ✨ What it does

- **Audio → MIDI** — feed it an MP3/WAV/FLAC (or a link from 1000+ sites) and get a piano transcription.
- **Video → MIDI** — reads piano-tutorial videos off the screen, and cross-checks them against the sound.
- **State-of-the-art piano engine** — built on a dedicated high-resolution piano transcription model, so it captures the real notes instead of producing ghost notes.
- **Built-in preview** — hear the result on a real piano sound and watch it on a piano roll + 88-key keyboard before saving.
- **Playability controls** — instantly thin out the notes (full → two-hands → melody only) without re-running the AI.
- **Letter sheets** — export a Virtual-Piano letter sheet, transposed so it is actually playable, with a difficulty rating.
- **Library match** — finds ready-made MIDIs of the same song from public libraries, so you can compare with your transcription.
- **Saves straight to Velo** — drops the `.mid` into your Velo queue automatically.

## ⬇️ Download & install

1. Grab the latest **[VeloScribe-Setup](https://github.com/brenucode/veloscribe/releases/latest)** from Releases.
2. Run it — it installs to your user folder (no admin needed) and adds a Start Menu shortcut.
3. Open VeloScribe, drop a song or paste a link, and hit **Convert**.

> Windows may show a "Windows protected your PC" notice for a new app — click **More info → Run anyway**.

**Already on an older version?** This one hop is manual — download and run the
installer above and it upgrades in place, keeping your settings. From v0.3
onwards VeloScribe checks for new versions itself and offers to update with one
click.

## 🎬 How to use

1. **Drop** an audio file or **paste** a link.
2. Wait for the transcription (the preview appears automatically).
3. Adjust **Playability** / **Cleanup** to taste, press play to preview.
4. **Save to Velo** — done.

## 🙋 FAQ

**Does it work offline?** Yes for files — including videos. Links need internet to download the audio.

**What kind of video can it read?** A piano tutorial where the notes fall onto a keyboard on screen (the Synthesia layout). If there is no keyboard in the picture, VeloScribe just listens to it instead.

**What does it cost?** Free.

**Is my audio uploaded anywhere?** No — transcription runs 100% locally on your machine.

---

<div align="center">

Made by **brenu** · companion tool for [Velo](https://github.com/brenucode/velo-midiplayer)

</div>
