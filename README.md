### Hello, welcome to my profile! 👋

<img src="https://img.shields.io/static/v1?label=Overview&message=SwintexD&color=f8efd4&style=for-the-badge&logo=GitHub" alt="Static GitHub">

<p>Let's connect!<br/> I am a <strong>Fullstack Developer</strong>.</p>

<img src="https://raw.githubusercontent.com/MicaelliMedeiros/micaellimedeiros/master/image/computer-illustration.png" alt="developer illustration" width="280px" align="right"/>

---

### 👨‍💻 About Me

<p align="left">
  Hi! My name is <strong>Vinicius</strong>. I’m a Fullstack Developer passionate about technology, automation, and creative solutions.<br>
  I’m currently working on projects involving <strong>real-time data scraping</strong>, <strong>automations</strong>, and <strong>scalable web platforms</strong>. 💻<br>
</p>

---

### 🦄 Languages / Frameworks I Use:
<p align="left">
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <br/>
  <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white"/>
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black"/>
  <img src="https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white"/>
  <img src="https://img.shields.io/badge/Puppeteer-40B5A4?style=for-the-badge&logo=puppeteer&logoColor=white"/>
  <img src="https://img.shields.io/badge/Playwright-2A2A2A?style=for-the-badge&logo=playwright&logoColor=green"/>
</p>

---

### 💼 Tools & Technologies:
<p align="left">
  <img src="https://img.shields.io/badge/VSCode-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white"/>
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white"/>
</p>

---
### 📜 Projects:
<details>
  <summary>📦  </summary>
<p align="left">
  <a href="https://github.com/SwintexD/bAUTO" target="_blank">
    <img src="https://img.shields.io/badge/b%20AUTO-3d89fc?style=for-the-badge&logo=%20&logoColor=white"/>
    </a>
</p>
<p align="left">
  <a href="https://github.com/SwintexD/Telegram-Bot-v1.0.1" target="_blank">
    <img src="https://img.shields.io/badge/Telegram%20BOT-3d89fc?style=for-the-badge&logo=%20&logoColor=white"/>
    </a>
</p>
<p align="left">
  <a href="https://github.com/SwintexD/NexRole" target="_blank">
    <img src="https://img.shields.io/badge/Nex%20Role-231F20.svg?style=for-the-badge&logo=&logoColor=white"/>
    </a>
</p>
<p align="left">
  <a href="https://github.com/SwintexD/C2S" target="_blank">
    <img src="https://img.shields.io/badge/cDealer%20(virtual agent)-231F20.svg?style=for-the-badge&logo=&logoColor=white"/>
    </a>
</p>

</details>

---
### 🌍 Open Source Contributions:

<p align="left">
  <a href="https://github.com/morluto/rea" target="_blank">
    <img src="https://img.shields.io/github/stars/morluto/rea?style=for-the-badge&logo=github&label=morluto%2Frea%20stars&color=f8d866&labelColor=231F20" alt="morluto/rea stars"/>
  </a>
  <a href="https://github.com/morluto/rea/pulls?q=is%3Apr+author%3ASwintexD+is%3Amerged" target="_blank">
    <img src="https://img.shields.io/github/issues-search/morluto/rea?query=is%3Apr%20author%3ASwintexD%20is%3Amerged&style=for-the-badge&logo=git&logoColor=white&label=merged%20PRs&color=8957e5&labelColor=231F20" alt="merged PRs"/>
  </a>
  <br/>
  <sub>Reverse engineering toolkit: from app behavior down to native binaries.</sub>
</p>

| Contribution | Status |
|---|---|
| [fix(artifacts): disclose NDS bytes past the declared cartridge capacity (#19860)](https://github.com/morluto/rea/pull/19860)<br/><sub>The NDS reader reported `complete` coverage even when bytes were appended to a ROM. Bytes past the cartridge capacity the header declares are now reported, while `0xFF` padding up to the chip size and the trailing signature of trimmed dumps stay `complete`.</sub> | ![Merged](https://img.shields.io/badge/merged-8957e5?style=flat-square&logo=github&logoColor=white) |
| [fix(model): disclose unindexed GGUF bytes past the writer's alignment padding (#19862)](https://github.com/morluto/rea/pull/19862)<br/><sub>Bytes after the last GGUF tensor were neither rejected nor disclosed, so `tensor_ranges` stayed `complete`. That tail now adds a limitation and lowers `tensor_ranges` to `partial`, except the alignment padding GGUF writers add after the last tensor.</sub> | ![Merged](https://img.shields.io/badge/merged-8957e5?style=flat-square&logo=github&logoColor=white) |
| [fix(artifacts): disclose unexplained bytes between the FIT devicetree and image data (#19859)](https://github.com/morluto/rea/pull/19859)<br/><sub>The FIT reader reported `complete` coverage over bytes between the devicetree and the external image data that were never examined. Those gaps now give `unknown` coverage and a limitation, except the zero-filled alignment ranges mkimage itself writes.</sub> | ![Merged](https://img.shields.io/badge/merged-8957e5?style=flat-square&logo=github&logoColor=white) |

<details>
  <summary><strong>Show 10 more contributions</strong></summary>

| Contribution | Status |
|---|---|
| [fix(sqlite): classify short foreign files by their divergent header prefix (#19811)](https://github.com/morluto/rea/pull/19811)<br/><sub>A non-SQLite file shorter than the 16-byte SQLite header was reported as a damaged database, while the same bytes padded past 16 bytes were reported as a foreign file. Short files whose bytes already differ from the header are now classified as foreign.</sub> | ![Merged](https://img.shields.io/badge/merged-8957e5?style=flat-square&logo=github&logoColor=white) |
| [fix(javascript): refuse a regexp literal as a timers schedule callback (#19812)](https://github.com/morluto/rea/pull/19812)<br/><sub>The timers analysis reported a schedule for `setTimeout(/x/, 0)` from `node:timers`, although Node throws before any timer exists. A regexp literal callback is now refused like the other non-function literals.</sub> | ![Merged](https://img.shields.io/badge/merged-8957e5?style=flat-square&logo=github&logoColor=white) |
| [fix(artifacts): account in-pack bytes the Godot PCK directory does not claim (#19733)](https://github.com/morluto/rea/pull/19733)<br/><sub>The Godot PCK reader claimed complete coverage whenever the directory loaded, hiding gaps and padding no member claims. It now reports `unknown` coverage and a limitation describing those bytes.</sub> | ![Merged](https://img.shields.io/badge/merged-8957e5?style=flat-square&logo=github&logoColor=white) |
| [fix(artifacts): account Deno standalone bytes outside VFS members (#19731)](https://github.com/morluto/rea/pull/19731)<br/><sub>The Deno standalone reader claimed complete coverage while the npm snapshot and unclaimed bytes in the virtual filesystem region were never exposed. It now reports `unknown` coverage and names the unaccounted bytes, like the ZIP and ASAR readers.</sub> | ![Merged](https://img.shields.io/badge/merged-8957e5?style=flat-square&logo=github&logoColor=white) |
| [fix(artifacts): account CArchive bytes the PyInstaller TOC does not list (#19732)](https://github.com/morluto/rea/pull/19732)<br/><sub>The PyInstaller reader claimed complete coverage from the table of contents alone, hiding gaps between members. It now reports `unknown` coverage with the byte count, range count and first offset of those gaps.</sub> | ![Merged](https://img.shields.io/badge/merged-8957e5?style=flat-square&logo=github&logoColor=white) |
| [fix(cli)!: require decimal slice bounds in --filter-output expressions (#19715)](https://github.com/morluto/rea/pull/19715)<br/><sub>`--filter-output` parsed slice bounds with `Number()`, so `rows[0x10]` selected index 16 and `rows[1e3]` index 1000. Slice bounds now must be plain decimal numbers, matching the CLI's own error text and grammar.</sub> | ![Merged](https://img.shields.io/badge/merged-8957e5?style=flat-square&logo=github&logoColor=white) |
| [fix(devicetree): disclose bytes beyond the declared totalsize (#19714)](https://github.com/morluto/rea/pull/19714)<br/><sub>The flattened devicetree parser reported complete coverage even when bytes followed the declared `totalsize`. It now reports partial coverage, the trailing byte count and a limitation.</sub> | ![Merged](https://img.shields.io/badge/merged-8957e5?style=flat-square&logo=github&logoColor=white) |
| [fix(electron): accept forward-slash spellings of the fused framework target (#19717)](https://github.com/morluto/rea/pull/19717)<br/><sub>On Windows, a forward-slash path to the Electron framework binary failed the containment check and was refused as a symlink escape. Both sides of the comparison are now normalized, so either spelling works.</sub> | ![Merged](https://img.shields.io/badge/merged-8957e5?style=flat-square&logo=github&logoColor=white) |
| [docs: cite the currently pinned client SDK and Playwright versions (#19716)](https://github.com/morluto/rea/pull/19716)<br/><sub>Two docs cited dependency versions that no longer matched `package.json` (client SDK 2.3.1, Playwright 1.58.2). Updated them to the pinned 2.4.0 and 1.65.2.</sub> | ![Merged](https://img.shields.io/badge/merged-8957e5?style=flat-square&logo=github&logoColor=white) |
| [fix(browser): match the win32 environment snapshot spelling for SystemRoot (#8387)](https://github.com/morluto/rea/pull/8387)<br/><sub>On Windows the browser environment allowlist looked up `SystemRoot`, but the environment snapshot uppercases every name, so the entry never matched. Aligned it with `SYSTEMROOT`, the spelling the Electron allowlist already used.</sub> | ![Merged](https://img.shields.io/badge/merged-8957e5?style=flat-square&logo=github&logoColor=white) |

</details>

---
### 💌 Get in Touch

<p align="left">
  <a href="https://www.linkedin.com/in/vinicius-h-menezes/" target="_blank">
    <img src="https://img.shields.io/badge/-Linkedin-0e76a8?style=flat-square&logo=Linkedin&logoColor=white"/>
  </a>
</p>
