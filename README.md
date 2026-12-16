<h1 align="center">André Miller Fleck</h1>

<p align="center">
  <strong>Full-Stack Developer · Product Builder</strong><br/>
  I design, build and ship small, sharp tools that people install and use every day.
</p>

<p align="center">
  React · TypeScript · Next.js · Node.js · Python · Rust · AI/LLMs
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/andrefleckm/">LinkedIn</a>
  ·
  <a href="https://x.com/andrefleckm">X</a>
  ·
  <a href="https://www.behance.net/dreds">Behance</a>
  ·
  <a href="https://discord.gg/Hx8Ak5WrPW">Discord</a>
</p>

---

## About

I build digital products end to end: front end, back end, APIs, browser extensions, desktop apps and AI-assisted automation.

My core stack is **React, TypeScript, Next.js, Node.js and Python**. New desktop apps are written in **Rust**.

I care about the point where engineering, product thinking and interface quality meet. My background in **Graphic Design** shapes how I build: clear hierarchy, honest copy, interfaces that explain themselves.

---

## Shipping now

Each project has its own repo with a plain-language README, install steps and versioned releases.

### Browser extensions

<table>
  <tr>
    <td width="56" align="center"><img src="https://raw.githubusercontent.com/DredsGG/midas/main/extension/images/icon-128.png" width="40" alt="Midas" /></td>
    <td><a href="https://github.com/DredsGG/midas"><strong>Midas</strong></a>&nbsp;&nbsp;<a href="https://chromewebstore.google.com/detail/ccjfchpfhheolphfceicpcflonpddiao"><img src="https://img.shields.io/badge/Chrome_Web_Store-available-4285F4?logo=googlechrome&logoColor=white" alt="Midas on the Chrome Web Store" align="absmiddle" /></a><br/>Duolingo autopilot: lesson and story solvers plus an Auto Grind that takes the whole path to Legendary, with an in-page HUD.<br/><sub>JavaScript · Manifest V3 · React fiber · Shadow DOM</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/DredsGG/salva-stories/main/extension/icons/icon-128.png" width="40" alt="Salva Stories" /></td>
    <td><a href="https://github.com/DredsGG/salva-stories"><strong>Salva Stories</strong></a>&nbsp;&nbsp;<a href="https://chromewebstore.google.com/detail/mdoofhlnnibgoeojkebijikljamgempe"><img src="https://img.shields.io/badge/Chrome_Web_Store-available-4285F4?logo=googlechrome&logoColor=white" alt="Salva Stories on the Chrome Web Store" align="absmiddle" /></a><br/>Saves the Instagram story on screen: photos at original resolution, videos with sound, DASH tracks muxed in the browser.<br/><sub>JavaScript · Manifest V3 · fMP4 · Playwright E2E</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/DredsGG/sintonia/main/extension/icons/icon-128.png" width="40" alt="Sintonia" /></td>
    <td><a href="https://github.com/DredsGG/sintonia"><strong>Sintonia</strong></a><br/>YouTube, tuned once: speed, quality and volume remembered per channel, a queue for your Subscriptions (Em Dia), SponsorBlock skipping and player extras, with no account and no server.<br/><sub>JavaScript · Manifest V3 · Shadow DOM · Playwright tests</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/DredsGG/brasa/main/extension/icons/icon-128.png" width="40" alt="Brasa" /></td>
    <td><a href="https://github.com/DredsGG/brasa"><strong>Brasa</strong></a><br/>A cleaner TikTok on your computer: no ads, LIVE or shop videos in the feed, a streak keeper for the chats you choose, video download with sound and auto scroll, with no account and no server.<br/><sub>JavaScript · Manifest V3 · Shadow DOM · Playwright tests</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/DredsGG/maratona/main/extension/icons/icon-128.png" width="40" alt="Maratona" /></td>
    <td><a href="https://github.com/DredsGG/maratona"><strong>Maratona</strong></a><br/>Crunchyroll on autopilot: presses the player's own Skip Intro, Skip Credits and Next episode buttons, and puts a watched-% ring on every show in your queue that glows when a new episode drops.<br/><sub>JavaScript · Manifest V3 · Shadow DOM · Playwright E2E</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/DredsGG/plateia/main/extension/icons/128.png" width="40" alt="Plateia" /></td>
    <td><a href="https://github.com/DredsGG/plateia"><strong>Plateia</strong></a><br/>Twitch and Kick companion: claims Drops and the Twitch points chest by itself, and a multi-live room where 2 lives at a time earn points and, on Twitch, you stay in every chat.<br/><sub>JavaScript · Manifest V3 · Twitch GQL</sub></td>
  </tr>
</table>

<sub>Midas runs on Chrome; the others on Chrome, Edge, Brave and Opera GX.</sub>

### Windows apps

<table>
  <tr>
    <td width="56" align="center"><img src="https://raw.githubusercontent.com/DredsGG/ciranda/main/ui/ciranda-256.png" width="40" alt="Ciranda" /></td>
    <td><a href="https://github.com/DredsGG/ciranda"><strong>Ciranda</strong></a><br/>Windows player that turns a folder and every subfolder into one queue of photos and videos, in order or deck-style shuffle.<br/><sub>Python · PySide6 · libmpv · C launcher · Rust + Slint rewrite in progress (<a href="https://github.com/DredsGG/ciranda/tree/rust">rust</a> branch)</sub></td>
  </tr>
</table>

---

## How I ship

- **Releases are built by CI, not by hand.** Publishing a `vX.Y.Z` tag runs a GitHub Actions workflow that builds the ready-to-install zip from that exact tag and attaches it to the release.
- **Downloads you can check.** Sintonia, Brasa and Maratona releases also carry a `SHA256SUMS.txt`: `sha256sum -c SHA256SUMS.txt`.
- **Tested headless in CI.** Sintonia, Brasa and Maratona run Playwright tests against real Chromium on Linux runners; Salva Stories runs its Node test suite there too.
- **Plain-language docs.** Every README says what the tool does and how to install it, step by step.

---

## Technical toolkit

<p>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=js,ts,react,nextjs,nodejs,python,rust,git,githubactions&theme=dark" alt="JavaScript, TypeScript, React, Next.js, Node.js, Python, Rust, Git and GitHub Actions" />
  </a>
</p>

**Languages:** JavaScript · TypeScript · Python · Rust  
**Front end:** React · Next.js  
**Back end:** Node.js · REST APIs · API integration  
**Browser:** Manifest V3 extensions · Shadow DOM · Playwright  
**Desktop:** Rust · Slint · PySide6 · libmpv  
**Delivery:** Git · GitHub Actions  
**AI & automation:** LLMs · AI-assisted workflows · Automation

---

## How I build

- turning a real problem into a product people actually use;
- building and connecting front-end and back-end systems;
- integrating APIs and AI-assisted workflows;
- treating usability and interface quality as part of the implementation;
- iterating from real use instead of treating software as a static deliverable.

---

## Design background

Before focusing on software, I worked in **Graphic Design, visual communication and client-facing work**. It still drives how I build: interface quality, information hierarchy, visual systems and communication.

**Design:** Graphic Design · UX/UI · Adobe Photoshop · Illustrator · InDesign

<a href="https://www.behance.net/dreds"><strong>View design work →</strong></a>

---

## Beyond the code

I've also worked across **pet care, real estate, retail and business environments**, with direct exposure to customers, operations, sales and practical problems outside a purely technical setting.

---

<p align="center">
  <a href="https://www.linkedin.com/in/andrefleckm/">LinkedIn</a>
  ·
  <a href="https://x.com/andrefleckm">X</a>
  ·
  <a href="https://www.behance.net/dreds">Behance</a>
  ·
  <a href="https://discord.gg/Hx8Ak5WrPW">Discord</a>
</p>
