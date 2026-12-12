<p align="center">
  <img src="assets/logo.png" width="88" alt="Vistrace">
</p>

<h1 align="center">Vistrace</h1>

<p align="center">
  <b>Turn an idea into working software, and watch it being built.</b><br>
  A local AI builder that asks what you want, plans it, builds it step by step,<br>
  and shows the whole project as a live architecture map.
</p>

<p align="center">
  <a href="https://github.com/teosam89/vistrace/releases/latest"><img src="https://img.shields.io/github/v/release/teosam89/vistrace?label=download&color=2563eb&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIuNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgM3YxMiIvPjxwYXRoIGQ9Ik02LjUgMTBsNS41IDUuNSA1LjUtNS41Ii8%2BPHBhdGggZD0iTTQgMTkuNWgxNiIvPjwvc3ZnPg%3D%3D" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20x64-1f2937?logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHJlY3QgeD0iMiIgeT0iMiIgd2lkdGg9IjkuNSIgaGVpZ2h0PSI5LjUiLz48cmVjdCB4PSIxMi41IiB5PSIyIiB3aWR0aD0iOS41IiBoZWlnaHQ9IjkuNSIvPjxyZWN0IHg9IjIiIHk9IjEyLjUiIHdpZHRoPSI5LjUiIGhlaWdodD0iOS41Ii8%2BPHJlY3QgeD0iMTIuNSIgeT0iMTIuNSIgd2lkdGg9IjkuNSIgaGVpZ2h0PSI5LjUiLz48L3N2Zz4%3D" alt="Windows x64">
  <img src="https://img.shields.io/badge/Linux%20x64-preview-1f2937?logo=linux&logoColor=white" alt="Linux x64 preview">
</p>

<p align="center">
  <a href="https://vistrace.org"><b>vistrace.org</b></a> · <a href="https://vistrace.org/download">Download</a>
</p>

<p align="center">
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a>
</p>

<p align="center">
  <img src="assets/demo.en.gif" width="920" alt="A reading check-in app's architecture map lighting up part by part as it was built, then the finished app: the streak, the heatmap and a new check-in">
</p>

> **Status:** 0.7.0 is the current release. Windows is the main platform, and a Linux preview is available. Vistrace is free to download and use. Its source code is not public.

## Why Vistrace

AI tools can write code fast. You often cannot tell what they built, why, or whether it is safe to keep. Vistrace builds your project in the open:

| | |
|---|---|
| **See it** | Your project is a live map of its parts. It is read from the code itself, never drawn by hand. Planned parts appear as outlines and fill in as they are built. |
| **Steer it** | Every change arrives as a card in plain words. Nothing enters your project until you press **Adopt**, and you can undo it later. |
| **Run it your way** | Use the subscriptions you already pay for, or an API key, and pick a different engine for each role. |
| **Keep it local** | Vistrace runs on your own computer. There is no telemetry, and your keys stay in the system keychain. |

<p align="center">
  <img src="assets/hero.png" width="920" alt="A project's architecture map in Vistrace, with every part built">
</p>

## What you can make

Type an idea and Vistrace first works out what kind of thing you mean, then asks, plans and builds it with a starter template that already runs. If the idea is not clear, it asks one question first: "What do you want to end up with?"

| Kind | What it is |
|---|---|
| **Websites and pages** | A site that shows something to visitors, or collects their answers. |
| **Tools and apps** | Something people use in the browser and keep data in. |
| **Mini-games** | Open the page and play a round in a few minutes. Nothing to install. |
| **Online shop** | A shop that shows products, takes orders and takes payment. |
| **Hardware devices** | A small device that collects readings, and a page to watch them. |
| **Video** | A film, music video, launch film or explainer, made as code. |

**Starter templates.** Each one is a small, tested project that opens on day one. The next steps turn it into yours.

| Template | In one line | Styles |
|---|---|---|
| Simple website | A home page, an about page, a menu or price list. Nothing is stored. | |
| Website with a small back end | A site that also keeps bookings, orders, sign-ups or a contact form. | |
| Content site | A personal page, blog, portfolio or event page. Packs: Event page, Portfolio. | Editorial, Showcase, Poster |
| App or tool | A tracker, calculator, planner or small tool. Your data stays in the project. Packs: Small business, Money, Health, Learning. | Soft Daylight, Precision Dark |
| Form collection | A sign-up, survey, RSVP or poll, with a results page and CSV export. | Document, One at a time, Event card |
| AI app | A small app that asks an AI model for you. It answers with samples until you lend it a key. | Quiet Paper, Deep Focus |
| Data dashboard | Turns your own CSV file into key figures, charts, filters and a table. | Paper Ledger, Night Console |
| Mini game | A browser game with a score and a best score. | Fireflies (2D), Test Bench (3D), Paper Valley (2.5D) |
| Temperature and humidity sensor | ESP32 firmware, an MQTT broker, a small back end and a dashboard, with a simulated sensor so it runs without hardware. | |
| Film made in code | A trailer, product demo or story film, one folder per shot. | |
| Launch film made in code | A 10 to 30 second product or brand film with moving type and an end card. | Colour Field, Minimal Premium |
| Music video made in code | A music video or lyric video cut to your song's own beats. | Poster Type, Ink and Paper, Night Cinema, Pop Cut |
| Explainer video made in code | An animated explainer in chapters, with one diagram that changes state. | Paper Diagram, Dark Schematic |

A **Style** is a look for one template. You can also have the AI make a Custom Style from words, a picture or a link, and save it under My Styles for later projects.

**Motion.** Every web template starts with real motion: an opening on the first screen, a scroll story or screen-to-screen transitions, and hover and press feedback.
- **The storyboard** is the first step of a web project. It shows every screen and how each turns into the next. Nothing is built until you adopt it, and you can ask for changes first.
- **Motion steps** then build each part of the movement, using the strongest model your engine can run (you can turn that off).
- **27 layouts** set how the pages are laid out and how the type moves, from one giant word to a newspaper front page. Nothing is applied until you pick one.
- **The Motion Check** opens, scrolls and presses the page in a screenshot browser. A step fails only on the basics: the motion library loads, no page errors, the page is not blank, the storyboard's elements are there and the animations really move something. Everything else is a hint on the Change Card.
- Web projects can use well-known libraries such as GSAP, three.js and Lenis, each at an exact, checked version.

**Video.** Video projects are built as code. When they are done, **Make the video file** turns the film into an MP4 on your own computer, with a Stop button. The screenshot browser it needs is downloaded once, after you agree.

## Made with Vistrace

Every one of these was built in real Vistrace runs, step by step, starting from a written idea. The quotes are each project's goal as recorded in its plan, and all the sample data is fictional. Each GIF is a few seconds cut from the product's own loop; the names and text inside are the products' own (in Chinese).

### Websites

<p align="center">
  <img src="assets/made/festival.gif" width="30%" alt="Tide Electronic Music Festival">
  <img src="assets/made/watch.gif" width="30%" alt="ORBIT Smartwatch">
  <img src="assets/made/coffee.gif" width="30%" alt="Mountain Coffee">
  <img src="assets/made/portfolio.gif" width="30%" alt="Lin Xia, Graphic Designer">
  <img src="assets/made/finance.gif" width="30%" alt="Yubai Personal Finance">
  <img src="assets/made/sensor.gif" width="30%" alt="Qi, Smart Home Panel">
</p>

- **潮汐电子音乐节** (Tide Electronic Music Festival) — Content site · Poster — "a festival page: a vertical scroll story in 6 scenes, with a 3D ocean wave drawn in code running through the whole page"
- **ORBIT 智能手表** (ORBIT Smartwatch) — Simple website — "a launch page for a high-end smartwatch called ORBIT"
- **山野咖啡** (Mountain Coffee) — Simple website — "a one-page brand site for a fictional specialty coffee brand, more like a piece of motion work: an opening, scenes that advance as you scroll, light and particles that follow the mouse"
- **林夏 · 平面设计师** (Lin Xia, Graphic Designer) — Content site · Editorial — "a one-page scroll-story portfolio for a fictional visual designer, built around 3D card storytelling and scroll motion"
- **余白 个人财务仪表盘** (Yubai Personal Finance) — Content site · Editorial — "a glass bank card on a fixed 3D stage that, as you scroll, turns into the balance, this month's spending, categories, budget, savings goal and bills"
- **栖 · 智能家居面板** (Qi, Smart Home Panel) — Content site · Showcase — "a whole-home sensor dashboard page, web only, with demo data and no real device"

### Shops

<p align="center">
  <img src="assets/made/sneaker.gif" width="30%" alt="SNKR Sneaker Shop">
  <img src="assets/made/flower.gif" width="30%" alt="Bloom Studio">
</p>

- **鞋柜 SNKR** (SNKR Sneaker Shop) — Website with a small back end — "a shop for new, genuine streetwear sneakers, with the focus on colourful motion and interaction; the customer picks a shoe and size and sends an order, and the owner follows up by hand"
- **花间集 Bloom Studio** — Content site · Showcase — "a flower shop site shown in the browser only, winning people over with an opening animation, a 3D bouquet, a scroll story and rich micro-interactions; the shop and the stock back office are visual demos on fake data"

### Mini games

<p align="center">
  <img src="assets/made/runner.gif" width="30%" alt="Sunset Highway">
  <img src="assets/made/td.gif" width="30%" alt="Paper Valley Guard">
  <img src="assets/made/rhythm.gif" width="30%" alt="Beat Lighthouse">
</p>

- **落日公路** (Sunset Highway) — Mini game · Test Bench (3D) — "a 3D racing runner mini game for the web"
- **纸谷守卫** (Paper Valley Guard) — Mini game · Paper Valley (2.5D) — "a 2.5D paper-craft tower defence mini game for the web"
- **节拍灯塔** (Beat Lighthouse) — Mini game · Fireflies (2D) — "a rhythm mini game for the web"

### Videos

<p align="center">
  <img src="assets/made/promo-film.gif" width="30%" alt="ORBIT Promo Film">
  <img src="assets/made/dataviz-film.gif" width="30%" alt="A Year in a Seaside Town">
</p>

- **ORBIT 宣传短片** (ORBIT Promo Film) — Launch film made in code · Minimal Premium — "a 20 to 30 second product promo film for the ORBIT smartwatch"
- **海边小城的一年** (A Year in a Seaside Town) — Explainer video made in code · Paper Diagram — "a 30 second silent landscape data animation: a fictional seaside town's temperature, visitors and power use from January to December, mostly big numbers and type, light, with one accent colour"

See them all, moving and full size, on the [product wall at vistrace.org](https://vistrace.org/#made).

## Architecture

<p align="center">
  <img src="assets/architecture.svg" width="920" alt="Two columns. The usual way: you write prompts to an AI agent, nothing sits in between, and your code is changed directly. With Vistrace: you describe the idea and press Adopt; Vistrace, on your own computer, asks until it is clear, splits the work into small steps, runs each step in its own copy, checks it with a second AI review, explains it on a plain-words Change Card and keeps a live map and spend limits; the same AI agents do the coding; your code changes only when you press Adopt.">
</p>

**How does it compare with Claude Code, Codex, OpenCode and the rest?** It is not one or the other: Claude Code and Codex are the Executors that do the coding inside Vistrace. Vistrace adds the layer around them.

<p align="center">
  <img src="assets/comparison.svg" width="920" alt="Comparison table of Claude Code, Codex, OpenCode, Kiro, Hermes Agent, WorkBuddy and Vistrace across six rows: what it is, before coding, where changes land, automatic checks and review, what you see, and whether it uses your existing subscription. Vistrace is a local app that drives the coding agents you already have; Dig asks until the idea is clear and the Planner splits it into steps; each step runs in its own git copy and reaches your project only when you press Adopt; Checks and a separate Evaluator review every step; you see a plain-words Change Card and a map read from your code; it drives the Claude Code and Codex you have installed.">
</p>

— means the official material we read (December 2026) does not say; it does not mean the tool lacks it.

## How it works

<p align="center">
  <img src="assets/how-it-works.svg" width="920" alt="How Vistrace works: you type an idea, Dig asks in rounds, the Planner splits it into steps, the Executor builds each step with Checks and an Evaluator, and you adopt each change from its Change Card">
</p>

1. **Type your idea** on the home page, in your own words. Vistrace works out what kind of project it is: a website, an app, a game, a shop, a device or a video.
2. **Answer a few rounds of questions.** Dig turns the answers into a plan, and flags blind spots and conflicts.
3. **Pick the steps.** The Planner splits the plan into small steps that run one after another.
4. **Watch it build.** Each step runs in its own isolated copy of the project. Then automatic Checks run, and an Evaluator reviews the result against what you asked for.
5. **Adopt or discard.** A Change Card explains each step in plain words. Adopt it, and the map lights up. Change your mind, and undo it.

<p align="center">
  <img src="assets/dig.png" width="360" alt="Dig asks its questions in plain words, in the language you wrote in">
  &nbsp;
  <img src="assets/change-card.png" width="360" alt="A Change Card: what the step changed, in plain words, and what to check">
</p>

**Then keep improving it.** A project moves in numbered iterations: building it the first time is iteration 1, and each later round of changes is the next one. The pencil in the top bar jots down an idea or a problem in a sentence (the Idea Box), and you pick which ones to take into the next iteration. When one closes, Vistrace writes plain-words notes, and you can undo a whole iteration.

The whole workflow, every role and every safety rule is shown inside the app, under **Settings › Workflow**.

## Built with Vistrace: Shuashua

<p align="center">
  <img src="assets/app-feed.en.png" width="30%" alt="The feed: one video per screen, with like, comment and share on the right">
  <img src="assets/app-comments.en.png" width="30%" alt="The comments drawer">
  <img src="assets/app-profile.en.png" width="30%" alt="The author's page with a grid of works">
</p>

Shuashua is a short-video web app, built with Vistrace from one paragraph:

> Shuashua: a short-video app. Swipe up and down to watch, one video per screen. Like, comment and share each video, and visit the author's page with a grid of all their works. Dark look, landscape videos shown whole over a blurred background, and a phone-width column on a computer. Each video has a few sample comments. The videos are my own work; I'll put them in a media folder with a list of their titles and captions.

- **Dig** asked two rounds of questions, and flagged a conflict between sharing links and running only on your own computer.
- **The Planner** split the plan into 5 parts. The map at the top of this page replays them being built.
- **8 steps** were built, checked and adopted, each with its own Change Card:
  - the video list;
  - the feed, in two steps;
  - like and share;
  - the comments drawer;
  - the author's page;
  - sample comments for every video;
  - deleting the starter's leftover pages.
- **One step failed** three times, because Vistrace's Executor could not yet delete files. That gap was fixed in Vistrace itself, and the deletion was then done as its own step.
- **It used about 280 turns** of a Claude subscription.
- **By hand,** the author only added the twelve video clips and a short list of their titles and captions. Every page and every line of code came from Vistrace steps.

The clips are the author's own short films. Shuashua is an original demo in the short-video genre, and is not affiliated with any platform. It also has a Chinese twin, 刷一刷, shown in the [Chinese README](README.zh-CN.md).

## Features

- **An idea-first home.** Start from one sentence, or from an example idea. Pick up where you left off, and see what is waiting for you.
- **A live architecture map.** Built from your code (package.json, Docker Compose, PlatformIO and more), with a timeline that replays how the architecture grew. Each line says in plain words how two parts are related, such as "reads and writes data". Parts that need you, or that changed since your last visit, are marked.
- **Starter templates that work on day one.** Websites, apps, forms, an AI app, a data dashboard, mini games, an IoT sensor and four kinds of video, each with its own Styles. See *What you can make* above. The IoT template runs on a simulated sensor, so you see a running dashboard without any hardware.
- **Motion that you approve first.** A storyboard step, motion steps and a Motion Check, with 27 layouts to choose from.
- **Iterations and an Idea Box.** Keep improving a project in numbered batches, and undo a whole one if you change your mind.
- **Video made into an MP4.** One click on the done card, on your own computer.
- **Any engine for any role.** Dig, the Planner, the Executor, the Evaluator, the Summarizer and the Reflector each get their own engine, model and thinking level. The lists come from each engine's own official interface.
- **You approve everything.** Change Cards, a diff when you want one, rollback, and a log of every step.
- **Spending you control.** Each subscription has a daily cap: Claude counts model turns, Codex counts calls. Paid APIs have per-task and daily limits. The limit is checked before each call starts.
- **A workflow you can see.** A map of the built-in workflow, with what each role reads and writes and which protections can never be switched off.
- **Optional roles you can switch off.** The Evaluator, the Summarizer and the Reflector can be turned off, for all projects or for one; in novice mode, only the Reflector can. The fixed protections stay on.
- **Custom roles.** Add a security reviewer, a test advisor or a docs updater from the role gallery, or write your own.
  - Reviewers can send a step back; advisors only comment.
  - Amenders can edit files within the step's own scope, in developer projects only.
  - You can try a role on a past task before you add it.
- **Three languages.** English, Simplified Chinese and Traditional Chinese, with a built-in user guide.

<p align="center">
  <img src="assets/workflow.png" width="920" alt="Settings › Workflow: the five stages, who does what at each, and the fixed protections">
</p>

## Engines

| Engine | You pay with | Notes |
|---|---|---|
| Claude Code | your Claude subscription | Sign in once with Claude Code. Its models and thinking levels are listed automatically. |
| Codex | your ChatGPT subscription | Works with the Codex app or CLI. Sign in with a one-time device code. |
| OpenAI API | an API key, per token | Prices are pre-filled and can be edited. |
| DeepSeek, Kimi and other compatible APIs | an API key, per token | Runs on Vistrace's own tool loop. |

You can mix them: for example, plan with one engine, build with another, and review with a third.

## Install

1. **Download** `Vistrace-Setup-<version>.exe` from [Releases](https://github.com/teosam89/vistrace/releases/latest).

2. **Open it.** Windows may show a blue box, "Windows protected your PC". This happens because Vistrace is new and not code-signed yet. Click **More info**, then **Run anyway**.

<p align="center">
  <img src="assets/install/smartscreen-1.en.png" width="400" alt="Windows protected your PC: click More info">
  <img src="assets/install/smartscreen-2.en.png" width="400" alt="Then click Run anyway">
</p>

3. **Install.** Tick **I have read and agree to the Vistrace License Agreement**, then click **Install**. It installs for your Windows account only, needs no administrator, and adds a desktop icon.

<p align="center">
  <img src="assets/install/installer-ready.en.png" width="520" alt="Tick the licence box, then click Install">
</p>

4. **Set it up.** The first time Vistrace opens, a short guide walks you through it:
   - pick your language;
   - pick the AI to use. If you choose a Claude or ChatGPT subscription and its app is not on your PC yet, Vistrace installs it and signs you in. You can also paste an API key, such as DeepSeek or Kimi;
   - pick where your projects go.

<p align="center">
  <img src="assets/install/wizard-choose-ai.en.png" width="400" alt="Choose the AI you want to use">
  <img src="assets/install/wizard-claude-ready.en.png" width="400" alt="Claude Code installed and signed in">
</p>

5. **Type your idea.** That is all.

**Every day,** double-click the Vistrace icon on your desktop. While Vistrace runs, an owl sits by the clock. Right-click it to open or quit Vistrace.

**Updates.** When a new version comes out, the bottom of the sidebar says so. Click **Download and install**. Vistrace updates itself and reopens, and your projects, settings and keys stay as they are. It never updates while a step is running. To turn the check off, go to **Settings › About**.

<p align="center">
  <img src="assets/install/update-dialog.en.png" width="640" alt="A new version is available: Download and install">
</p>

**Uninstall** from Windows **Settings › Apps › Installed apps › Vistrace**. Your projects and settings are kept.

**You need:**
- Windows 10 or 11 (x64), on a PC that only you use (Vistrace is not yet made for a PC that several Windows accounts share);
- one of: a Claude subscription, a ChatGPT subscription, or an API key.

Everything else, including Git and Node.js, comes with the installer.

<details>
<summary>Prefer a portable folder?</summary>

Download `vistrace-win-x64-<version>.zip` instead, unzip it anywhere and double-click **Start Vistrace**. **Stop Vistrace** stops it. The portable folder does not check for updates: to update, stop it and replace the folder. Your projects and settings are kept.

</details>

<details>
<summary>Linux (preview)</summary>

Download `vistrace-linux-x64-<version>.tar.gz` from [Releases](https://github.com/teosam89/vistrace/releases/latest), unpack it in a folder you own, and run `./start-vistrace.sh` inside it. `./stop-vistrace.sh` stops it. Vistrace updates itself from inside, as on Windows. To remove it, run `./vistrace uninstall` in a terminal.

You need 64-bit Linux with glibc 2.28 or newer (Ubuntu 20.04 or Debian 10 and newer) and `git`. Keys go into the system keyring (GNOME Keyring or KWallet); without one, you can set a key as an environment variable. There is no tray icon and there are no desktop notifications yet. It was tested in WSL and on Debian 10, not yet on a real Linux desktop.

</details>

## Privacy and safety

- **Local only.** The app runs at `127.0.0.1` and is never exposed to your network.
- **Nothing extra leaves your computer.** Only the model calls to the engines you chose, Dig's web research, package installs for projects it creates, the sign-in you start yourself, and, in the installed version, one anonymous check a day for a new Vistrace release (you can turn it off). There is no telemetry and no analytics.
- **Keys** live in the Windows Credential Manager (on Linux, the system keyring), never in files.
- **Signed updates.** Every update is signed, and Vistrace refuses one whose signature or files do not match.
- **Isolation.** Each step works in its own copy of the project, can only change its own files, and cannot touch your project's git history. Anything outside its scope is put back.
- **Hardware is never flashed.** IoT projects run against a simulated sensor until you flash a device yourself.

## FAQ

**Why does Windows say it protected my PC?**
Vistrace is new and not code-signed yet, so Windows SmartScreen does not know it. Click **More info**, then **Run anyway**. The installer is the one published on this page's Releases.

**Is Vistrace open source?**
No. Vistrace is free to download and use, but its source code is not published. The download includes the licences of the open-source components it uses.

**Does it cost anything?**
Vistrace itself is free. The AI work runs on your own subscription or API account.

**Does my code leave my computer?**
Only what the engine you chose needs for its work. That is the same as using that engine directly.

**macOS or Linux?**
Linux has a preview: see *Linux (preview)* under Install. macOS is planned.

**Can I use it if I cannot program?**
Yes. That is who it is designed for. Developers get a developer mode with more detail and control.

## Feedback

Found a bug or have an idea? Open an [issue](https://github.com/teosam89/vistrace/issues). Please include your Vistrace version (shown in Settings) and what you expected to happen.

## License

Vistrace is free to use for personal and commercial work. You may not redistribute, resell or reverse-engineer it. See [LICENSE](LICENSE.md) for the full terms, and `THIRD-PARTY-LICENSES.txt` in the download for the open-source components it includes.

The video clips in the Shuashua demo are © 小政zzzzz.

<p align="center">Made by <b>小政zzzzz</b></p>

<p align="center">
  <a href="https://star-history.com/#teosam89/vistrace&Date"><img src="https://api.star-history.com/svg?repos=teosam89/vistrace&type=Date" width="560" alt="Star history"></a>
</p>
