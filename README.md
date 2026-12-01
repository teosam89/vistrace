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
  <a href="https://github.com/teosam89/vistrace/releases/latest"><img src="https://img.shields.io/github/v/release/teosam89/vistrace?label=download&color=2563eb" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20x64-1f2937" alt="Windows x64">
  <img src="https://img.shields.io/badge/telemetry-none-1f8f5f" alt="No telemetry">
  <img src="https://img.shields.io/badge/price-free-1f8f5f" alt="Free">
</p>

<p align="center">
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a>
</p>

<p align="center">
  <img src="assets/demo.en.gif" width="920" alt="A project's architecture map lighting up part by part as it was built, then the finished app being scrolled">
</p>

> **Status:** early access, Windows first. Vistrace is free to download and use. Its source code is not public.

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

## How it works

```
  Idea  →  Requirements  →  Plan  →  Making  →  See it
   you       Dig asks        Planner   Executor   open the
   type      in rounds       splits    builds,    result in
   it                        it into   Checks +   your browser
                             steps     Evaluator
                                       review it
```

1. **Type your idea** on the home page, in your own words.
2. **Answer a few rounds of questions.** Dig turns the answers into a plan, and flags blind spots and conflicts.
3. **Pick the steps.** The Planner splits the plan into small steps that run one after another.
4. **Watch it build.** Each step runs in its own isolated copy of the project. Then automatic Checks run, and an Evaluator reviews the result against what you asked for.
5. **Adopt or discard.** A Change Card explains each step in plain words. Adopt it, and the map lights up. Change your mind, and undo it.

<p align="center">
  <img src="assets/dig.png" width="360" alt="Dig asks its questions in plain words, in the language you wrote in">
  &nbsp;
  <img src="assets/change-card.png" width="360" alt="A Change Card: what the step changed, in plain words, and what to check">
</p>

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
- **A live architecture map.** Built from your code (package.json, Docker Compose, PlatformIO and more), with a timeline that replays how the architecture grew.
- **Starter templates that work on day one.** A shop or café website, a site with an API, and an IoT temperature sensor (ESP32) with a simulated sensor, so you see a running dashboard without any hardware.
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

## Download

1. Download `vistrace-win-x64-<version>.zip` from [Releases](https://github.com/teosam89/vistrace/releases/latest) and unzip it anywhere.
2. Double-click **Start Vistrace**. It opens in its own window.
3. In **Settings**, sign in to Claude Code or Codex, or add an API key. Then type your idea.

**You need:**
- Windows 10 or 11 (x64);
- [Git for Windows](https://git-scm.com);
- at least one engine: Claude Code or Codex signed in, or an API key.

Node.js is included in the download.

To stop Vistrace, double-click **Stop Vistrace**. To update, replace the folder; your projects and settings are kept.

## Privacy and safety

- **Local only.** The app runs at `127.0.0.1` and is never exposed to your network.
- **Nothing extra leaves your computer.** Only the model calls to the engines you chose, Dig's web research, package installs for projects it creates, and the sign-in you start yourself. There is no telemetry, no analytics and no update checks.
- **Keys** live in the Windows Credential Manager, never in files.
- **Isolation.** Each step works in its own copy of the project, can only change its own files, and cannot touch your project's git history. Anything outside its scope is put back.
- **Hardware is never flashed.** IoT projects run against a simulated sensor until you flash a device yourself.

## FAQ

**Is Vistrace open source?**
No. Vistrace is free to download and use, but its source code is not published. The download includes the licences of the open-source components it uses.

**Does it cost anything?**
Vistrace itself is free. The AI work runs on your own subscription or API account.

**Does my code leave my computer?**
Only what the engine you chose needs for its work. That is the same as using that engine directly.

**macOS or Linux?**
They are planned. Windows comes first.

**Can I use it if I cannot program?**
Yes. That is who it is designed for. Developers get a developer mode with more detail and control.

## Roadmap

- [x] Windows release
- [x] Claude Code, Codex and OpenAI API engines, chosen per role
- [x] The workflow map
- [x] Switches for optional roles
- [x] Custom roles and the role gallery
- [ ] macOS and Linux releases

## Feedback

Found a bug or have an idea? Open an [issue](https://github.com/teosam89/vistrace/issues). Please include your Vistrace version (shown in Settings) and what you expected to happen.

## License

Vistrace is free to use for personal and commercial work. You may not redistribute, resell or reverse-engineer it. See [LICENSE](LICENSE.md) for the full terms, and `THIRD-PARTY-LICENSES.txt` in the download for the open-source components it includes.

The video clips in the Shuashua demo are © 小政zzzzz.

<p align="center">Made by <b>小政zzzzz</b></p>

<p align="center">
  <a href="https://star-history.com/#teosam89/vistrace&Date"><img src="https://api.star-history.com/svg?repos=teosam89/vistrace&type=Date" width="560" alt="Star history"></a>
</p>
