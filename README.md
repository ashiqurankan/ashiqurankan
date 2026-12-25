<img src="assets/header.svg" width="100%" alt="Ashiqur Rahman Ankan. Creative lead and software developer in Dhaka, Bangladesh.">

<p align="center">
  <a href="https://ashiqurankan.github.io"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://ashiqurankan.github.io/portfolio/"><b>Creative portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://ashiqurankan.github.io/dedstudio/"><b>Ded Studio</b></a> &nbsp;·&nbsp;
  <a href="https://instagram.com/ankanisded___"><b>Photography</b></a> &nbsp;·&nbsp;
  <a href="mailto:ashiqurankan@gmail.com"><b>Email</b></a>
</p>

I design products, then I build them. Under the name **Ded Studio** I make software for Linux, iPad and the web. At BRAC University I study Computer Science and Engineering, and I lead a creative team of about 30 as Director of the Creative Department at BUIGC, the BRAC University Indoor Games Club.

<table>
<tr>
<td width="50%" valign="top">
<h3>As a developer</h3>
I take products from first sketch to working release: native apps, real-time web apps and desktop tools. I like the hard parts, such as on-device vision, peer-to-peer video and offline sync.
</td>
<td width="50%" valign="top">
<h3>As a creative lead</h3>
I set the direction, brief the team and review every deliverable. That covers identity, campaigns, photography and video for university sporting events and client brands.
</td>
</tr>
</table>

<img src="assets/ticker.svg" width="100%" alt="Software, brand identity, interfaces, creative direction, photography, motion">

## Software

### DedNotch

**A MacBook-style dynamic notch for the Linux desktop.**

<a href="https://github.com/ashiqurankan/dednotch"><img src="assets/dednotch.svg" width="100%" alt="DedNotch screens in rotation: media player, calendar, file shelf, volume HUD and closed notch"></a>

Media controls with synced lyrics, a drag-and-drop file shelf, calendar, battery status and a volume HUD, all in one small notch at the top of the screen. It installs for a single user, without root.

`Python` `GTK 3` `Cairo` `GStreamer` &nbsp; **[View the code →](https://github.com/ashiqurankan/dednotch)**

<details>
<summary><b>How it's built</b></summary>
<br>

- Talks to Spotify, browsers, VLC and other players through MPRIS, the Linux standard for media control.
- Reads events from GNOME Calendar and `.ics` files, and battery state from UPower.
- Renders its own screens offscreen, so the screenshots above can be regenerated with one command.
- Based on [boring.notch](https://github.com/TheBoredTeam/boring.notch) for macOS, and released under GPL-3.0.

</details>

### DEDBOOTH

**Two cameras, one photograph.**

<a href="https://dedbooth.vercel.app"><img src="assets/dedbooth.svg" width="100%" alt="Illustration: two people on separate screens come together in one photograph"></a>

A photobooth for people who are far apart. Open a private room, invite someone, and you both come out in the same picture, even with an arm around each other.

`TypeScript` `React` `WebGL 2` `WebRTC` `MediaPipe` &nbsp; **[Try it live →](https://dedbooth.vercel.app)** &nbsp; **[View the code →](https://github.com/ashiqurankan/dedbooth)**

<details>
<summary><b>How it's built</b></summary>
<br>

- Cuts each person out of their background on their own device. A small model runs live, and a larger one runs on each captured photo.
- Tracks poses to decide who is in front for each body part, then compares the two people pixel by pixel.
- Sends photos between the two browsers over WebRTC. They are never stored on a server.
- Composites background, shadows, people and matched lighting in a custom WebGL 2 engine.

</details>

### dedpad

**A native iPad notebook you can build without a Mac.**

<a href="https://github.com/ashiqurankan/dedpad"><img src="assets/dedpad.svg" width="100%" alt="Illustration: hand-drawn shapes snap into a clean circle and triangle"></a>

Handwriting with Apple Pencil, PDF annotation, 26 paper templates and search that can read your handwriting. Draw a rough shape, hold the Pencil still, and it snaps into a clean one.

`Swift` `SwiftUI` `PencilKit` `PDFKit` &nbsp; **[View the code →](https://github.com/ashiqurankan/dedpad)**

<details>
<summary><b>How it's built</b></summary>
<br>

- Builds and installs from Linux with [xtool](https://github.com/xtool-org/xtool).
- Keeps storage, templates and shape recognition in a separate core that is tested on Linux without the iOS SDK.
- Saves notebooks as plain, readable files on the iPad, with version history and damaged-file recovery.
- Offers optional backup to your own Google Drive, with access only to the files it created.

</details>

### ded notes

**A quiet space for everything on your mind.**

<a href="https://ded-notes.vercel.app"><img src="assets/dednotes.svg" width="100%" alt="Illustration: a note written offline on a laptop syncs to a phone"></a>

A notes app that keeps working offline and syncs when you're back. It installs on desktop, iPhone, iPad and Android from the browser.

`Next.js` `TypeScript` `Firebase` `Tiptap` `PWA` &nbsp; **[Try it live →](https://ded-notes.vercel.app)** &nbsp; **[View the code →](https://github.com/ashiqurankan/ded-notes)**

<details>
<summary><b>How it's built</b></summary>
<br>

- Shows honest sync status, so you always know whether a note is saved on the device or in the cloud.
- Keeps the other version in history when the same note is edited on two devices at once.
- Limits every note to its owner with Firestore security rules.
- Exports to PDF, images, Markdown and JSON, so your notes are never locked in.

</details>

## Creative direction

<table>
<tr>
<td width="33%"><img src="https://raw.githubusercontent.com/ashiqurankan/ashiqurankan.github.io/main/portfolio/assets/spikefest-2.jpg" width="100%" alt="Spike Fest team registration poster in navy and yellow"></td>
<td width="33%"><img src="https://raw.githubusercontent.com/ashiqurankan/ashiqurankan.github.io/main/portfolio/assets/smash-2.jpg" width="100%" alt="Smashflake registration poster with an ice-blue snowflake logo"></td>
<td width="33%"><img src="https://raw.githubusercontent.com/ashiqurankan/ashiqurankan.github.io/main/portfolio/assets/smash-3.jpg" width="100%" alt="Smashflake logo for table tennis and carrom"></td>
</tr>
</table>

| Project | My part |
|---|---|
| **Club Wars** | Came up with this inter-club tournament, designed its identity and led the campaign from logo to event day |
| **Spike Fest** | Registration and promotional graphics for an inter-university volleyball tournament |
| **Smash & Rising Star** | Two full campaigns, from first announcement to photo and video recap |
| **AYAD'S** | Design Lead: visual direction, product photography and the monthly content calendar |

**About 30** creatives led · **10+** event campaigns · **100+** creative assets · **20+** videos and recaps · **15+** freelance clients

**[See the full creative portfolio →](https://ashiqurankan.github.io/portfolio/)**

<img src="https://raw.githubusercontent.com/ashiqurankan/ashiqurankan.github.io/main/portfolio/assets/skyline.jpg" width="100%" alt="Dhaka skyline in silhouette under a deep blue evening sky">
<p align="center"><sub>Dhaka skyline, from my <a href="https://instagram.com/ankanisded___">ongoing photo journal</a></sub></p>

## Experience

| When | What |
|---|---|
| **2026 – now** | Director, Creative Department, BUIGC |
| **Dec 2025 – now** | Design Lead, AYAD'S |
| **6+ years** | Freelance designer and creative, about 30 projects |
| **Expected 2028** | BSc in Computer Science and Engineering, BRAC University |
| **2023** | Team Champion, BTV Bangla Debate Competition |

## Toolkit

| | |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, Swift, Java |
| **Apps and web** | React, Next.js, SwiftUI, GTK, Firebase, Supabase, WebRTC, WebGL |
| **Design** | Figma, Photoshop, Illustrator |
| **Photo and video** | Lightroom, Premiere Pro, After Effects, Sony ZV-E10 |

<a href="mailto:ashiqurankan@gmail.com"><img src="assets/footer.svg" width="100%" alt="Have an idea? Let's make it. Email ashiqurankan@gmail.com"></a>

I'm open to internships, part-time and full-time roles, and project work, on-site, hybrid or remote. Write to me at **[ashiqurankan@gmail.com](mailto:ashiqurankan@gmail.com)**.
