![Darren Labs banner](images/darren-labs-hero.webp)


# Tri Adi Setiawan

### Darren Lieu


I run **Darren Labs**, a one-person agentic AI studio in Indonesia, working toward becoming an AI architect.

I build because I got tired of watching engineers lose hours to repetitive power-system CAD and calculation work. So I build agents that capture, read, decide, and act, with human-in-the-loop verification before anything ships. I set the direction, my agent fleet handles the execution, and nothing goes out unchecked.


**Company site:** [Darren Labs](https://darrenlabs.pages.dev/) · **LinkedIn:** [Darren Labs](https://www.linkedin.com/company/darren-labs/) · **Daily builds:** [@darren.lin_ai](https://www.instagram.com/darren.lin_ai)


---

## Darren Labs

![Darren Labs studio](images/media-generation-media-generation-readme-darren-0-1b1f1a6c-5990-476e-9c17-3cc7f2dd1005.webp)

The studio site is a scroll-driven 3D story. Everything below shipped from it.

Portfolio 2026: a 10-page catalog of the studio's six products.


---

## Flagships

### [Omni Eyes](https://omnieyes.pages.dev/)

![Omni Eyes globe](images/media-generation-media-generation-readme-omni-j-0-e322a4ab-6a5e-4f4f-8192-174c045b1778.webp)


<img src="https://omnieyes.pages.dev/logo.svg" width="72" alt="Omni Eyes logo">


A real-time earth-intelligence globe built on Cesium. Live aircraft, vessels, satellites, and fire data on one map. It builds on the open-source God's Eye viewer, with live public CCTV from Indonesian cities streamed in as HLS.


`JavaScript` · `Cesium` · `Vite` · `HLS.js` · `Cloudflare Workers`


### [VoltWorks Power](https://voltworks-power.pages.dev/) · [source](https://github.com/DarthSandD/voltworks-power)

![VoltWorks Power workstation](images/media-generation-media-generation-readme-voltwo-0-720c8842-8bff-4c3c-acab-cb772a22a311.webp)


The electrical engineer's daily driver, in a browser tab. Voltage drop, cable sizing, transformer sizing, fault levels, and arc-flash to IEEE 1584, plus interactive single-line diagrams that save your work. No install, no backend, works offline.


`HTML` · `JavaScript`


### [MEP Suits](https://mepsuits.pages.dev/) · [source](https://github.com/DarthSandD/mep-suits)

![MEP Suits building cutaway](images/media-generation-media-generation-readme-mep-ja-0-1f00cc62-4945-43b2-973a-4f497fea9401.webp)


Eight building-services calculators (HVAC, duct, electrical, plumbing, and more) with live recalculation as you type, and a 3D system viewer with real equipment models where you can switch components and watch the system change. One page, no signup, works on site.


`HTML` · `JavaScript`


---

## DarrenCode and the agent stack

### [DarrenCode](https://github.com/DarthSandD/DarrenCode)

VS Code on your phone, with AI agents inside. A full VS Code IDE on Android, with Claude Code, a hosted agent room, and model routing built in. In build, no release yet.


`Kotlin` · `TypeScript` · `Claude Agent SDK`


### [Styx Router](https://github.com/DarthSandD/styx-router)

Routes your coding agents to 40+ providers through one local endpoint. RTK cuts 20-40% of tokens, and when a subscription runs out it falls back to cheap, then free. v0.1.0, a fork of 9Router.


`TypeScript` · `Next.js` · `Node.js`


### [StyxRoom](https://github.com/DarthSandD/styxroom)

One room for you, your team, and your AI coding agents. Open source and self-hosted, with a lead agent that routes work and live progress on every task. v0.1.0, a fork of SuperHive, AGPL-3.0, and it stays public.


`TypeScript` · `Electron` · `Node.js`


---

## More Darren Labs products

### [DarrenLM](https://github.com/DarthSandD/darrenlm)

Claude CLI and Hermes CLI on Android, running natively as ARM64 Linux binaries inside the app, with VS Code via code-server. v1.2.18. Hermes is proven working; the acceptance gate is not passed yet.


`Flutter` · `Dart` · `Termux` · `Python`


### [Agent Room](https://github.com/DarthSandD/agent-room)

A thin Android WebView shell for the Agent Room. The APK opens the configured room URL, and GitHub Actions builds the debug APK. Created 4 Dec 2026.


`Kotlin` · `GitHub Actions`


### [FlutterKit](https://flutterhubsaas.vercel.app/)

![FlutterKit app templates](images/media-generation-media-generation-readme-flutte-0-75d428b8-038a-417e-aaa6-60fd4b4c117e.webp)


A catalogue of Flutter templates, each built from a real app with its full source tree. 26 templates across 19 categories, 6 free. The store is closed while checkout is set up.


`Flutter` · `Dart`


### Camellia

![Camellia retro camera](images/media-generation-media-generation-readme-camell-0-3b1136fd-1fa9-40e1-8d53-4f448b8f7960.webp)


A retro camera app, rebuilt premium. Fifteen film looks in the Vintage 135 picker, with Tone, Color and Palette controls. v42 built, v41 deployed. The target is parity with GCam, the stock Samsung camera, and the Apple camera.


`Flutter` · `Dart`


### [iOS Touch](https://github.com/DarthSandD/ios-touch)

![iOS Touch spring motion](images/media-generation-media-generation-readme-iostou-0-ba5e38f8-b2dd-40f4-a1ed-6c77140fe4f3.webp)


Spring and rubber-band touch motion for iOS-style interfaces.


`Swift` · `Flutter` · `Dart`


### Saku: QRIS finance app (private beta)

![Saku budget app](images/media-generation-media-generation-readme-saku-j-0-f0d54fb8-ddbc-4e78-a035-25a119a67416.webp)


A salary-first finance app for Android, in Bahasa Indonesia. Scan a QRIS code to check and record a payment before you make it, split your salary into buckets that must add up, and turn on Strict Mode when a bucket goes over its limit. Offline first, with optional Supabase sync. Handoff to your bank or wallet app is always a tap you confirm, never automatic. v2.3.1, Android only.


`Flutter` · `Dart` · `Supabase` · `Hive`


### [Agent Org Fleet](https://github.com/DarthSandD/agent-org-fleet)

![Agent Org Fleet chart](images/media-generation-media-generation-readme-agent-0-799a2fba-d5ea-4799-83be-9fc0151418a3.webp)


The org chart behind the studio: 115 titled agent roles on a seniority ladder, each with its own written instructions, matched skills, and a reporting line. Public, so anyone can study how a one-person company staffs itself with agents.


---

## Personal projects and study tools

These are personal projects and study tools, not Darren Labs products.

### UT Tuton Generator

![UT Tuton Generator checklist](images/media-generation-media-generation-readme-ut-jap-0-a66cd16c-a79a-4703-a54e-2964c1873955.webp)


A small formatter for Universitas Terbuka students: paste a tuton discussion or assignment draft, get it back clean and ready to post. Built because I am one of those students.

Live tool suspended on Render, so no live link here for now.


`Python` · `Render`


### [Kelas Manajemen UT](https://darthsandd.github.io/kelas-manajemen-ut/)

![Kelas Manajemen UT study desk](images/media-generation-media-generation-readme-kelas-0-38729300-170d-41a0-9b34-f19473323b8c.webp)


A study platform for the whole S1 Manajemen programme, with recall pages and audio briefings across the subjects.


### [Signal Desk](https://darren-signaldesk.pages.dev/) · [source](https://github.com/DarthSandD/signal-desk)

![Signal Desk monitors](images/media-generation-media-generation-readme-signal-0-835e3bae-8125-4893-8e67-2034ef1a403e.webp)


<img src="https://darren-signaldesk.pages.dev/icon-512.png" width="72" alt="Signal Desk icon">


Live forex, crypto, and stock signals with plain BUY/SELL calls instead of chart archaeology. An installable PWA with a dark-first UI.


`HTML` · `JavaScript`


### [ocr-automation](https://github.com/DarthSandD/ocr-automation)

Offline Windows OCR automation: capture any window or region, import a PDF to CAD-grade raster, and arrange rows in a notepad. No cloud, no upload.


`C#` · `WPF` · `Tesseract`


---

## How I think about systems

### [AI Architecture Patterns](https://github.com/DarthSandD/ai-architecture-patterns)

![AI Architecture Patterns network](images/media-generation-media-generation-readme-aipatt-0-fa4e138e-e970-4aee-9778-5b2dca97abc4.webp)


A visual library for how AI systems fit together: diagrams, tradeoffs, runnable demos, and the part most write-ups skip, when not to use each pattern. This is my study notebook for becoming an AI architect, kept in public.

---

## Free personal reference guides

Personal reference guides I built for my own study and work, not Darren Labs products.

### [AutoCAD Hotkey and Command Guide](https://autocad-guide.pages.dev/) · [source](https://github.com/DarthSandD/autocad-guide)

![AutoCAD technical drawings](images/media-generation-media-generation-readme-autoca-0-8fe747fc-dfa0-4dd5-8a18-e5756765abaa.webp)


90+ commands across 8 categories. Search by command, hotkey, or plain intent, and each clip starts at the exact second the command is explained.


### [Autodesk Inventor Complete Guide](https://inventor-guide.pages.dev/) · [source](https://github.com/DarthSandD/inventor-guide)

![Inventor 3D assembly](images/media-generation-media-generation-readme-invent-0-f782bfda-4fe4-4cfb-85ac-ab24569e5474.webp)


Inventor from first sketch to assemblies, sheet metal, and iLogic, in one searchable page. Every topic is tagged by level and carries a tutorial clip.

---

## How I work

- I decide what gets built and in what order. Agents write, test, and check the work. I review the result before it goes out.
- If something cannot be verified, it does not get claimed. A green build and a screenshot beat a confident sentence.
- I prefer free and open infrastructure when it genuinely does the job. Low running cost is a design choice: it keeps every product alive without a funding round.
- Code goes to GitHub. Live state gets backed up outside any single machine.

## Stack I actually use

`Python` · `JavaScript / TypeScript` · `Flutter / Dart` · `Kotlin` · `C# / WPF` · `HTML / CSS`
`FastAPI` · `Three.js` · `Cesium` · `Supabase` · `Cloudflare Workers` · `Cloudflare Pages` · `Render` · `GitHub Actions`
`AI agent orchestration` · `LLM APIs` · `HLS streaming`

## Currently

- Saku QRIS Ledger v2.3.1 is in private beta, Android only, no Play release yet.
- DarrenCode is in build: VS Code on Android with Claude Code inside, now becoming a self-contained agent workspace with a hosted StyxRoom server. No release yet.
- Styx Router and StyxRoom launched 7 Dec 2026 at v0.1.0: the router and the agent room behind DarrenCode.
- DarrenLM is at v1.2.18 with Hermes proven working; the acceptance gate is not passed yet.
- Agent Room shipped 4 Dec 2026: an Android shell for the agent bridge room, CI-built APK.
- Growing Darren Labs from a one-person studio with an agent fleet into a real company
- Studying AI architecture in public, one pattern at a time

## Contact

**GitHub** · [@DarthSandD](https://github.com/DarthSandD)
**Company** · [Darren Labs on LinkedIn](https://www.linkedin.com/company/darren-labs/)
**LinkedIn** · [Tri Adi Setiawan](https://www.linkedin.com/in/tri-adi-setiawan-41b9131b5)
**Instagram** · [@darren.lin_ai](https://www.instagram.com/darren.lin_ai)
**Email** · [darren111@gmail.com](mailto:darren111@gmail.com)

Open to remote AI automation roles and collaborations, worldwide.
