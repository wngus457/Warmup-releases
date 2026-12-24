<p align="center"><img src="images/icon.png" width="112" alt="Warmup app icon"></p>
<h1 align="center">Warmup</h1>
<p align="center">AI runs your mobile app and tells you what broke.</p>
<p align="center"><b>English</b> · <a href="README.ko.md">한국어</a></p>
<p align="center"><a href="../../releases/latest"><b>Download for Mac (Apple silicon)</b></a></p>

Warmup is a desktop app for mobile developers and QA. Write what to check in plain sentences, and an AI operates your Android or iOS app on a real screen, step by step. It ends with a PASS, FAIL or BLOCKED verdict and a report with screenshots. Logs, network calls and performance are recorded along the way.

![A scenario test on two devices, from start to PASS](images/scenario-test.gif)

<sub>The app is available in English and Korean. These images show the real interface in Korean, with a made-up app and sample data.</sub>

## What it does

### Run a scenario

Write numbered steps and what you expect after each one.

```
Purpose: signing in on another device signs out the first one
Setup: two devices (A, B)
1. Open the app on A and sign in → Expect: the home screen appears
2. Sign in on B with the same account → Expect: the home screen appears on B
3. Go back to A → Expect: a "signed in on another device" notice appears
```

- Test on several devices at once, and mix Android and iOS in one test.
- If the AI needs something only you know, such as a verification code, it asks you and waits.
- After a PASS, the same test can be replayed without AI. It is faster and uses no tokens.
- A crash of the tested app turns the verdict into FAIL, whatever the AI decided.
- The AI is instructed not to press purchase, delete or report buttons.

### See where the AI went

The screen flow graph draws every screen the AI visited, with one line color per device.

![Screen flow graph of a test on two devices](images/screen-flow.png)

### Turn a description into scenarios

Describe a fix or a feature, or paste existing test code. Warmup splits it into scenarios you can edit and run one after another.

![Scenarios generated from a short description](images/scenario-generation.png)

### Look back at every test

Each run keeps its verdict, reason, time and tokens. Run it again with the same settings, or open the report as Markdown or PDF.

![Test history](images/history.png)

### Check logs, network and performance

Live system logs, your app's own events, network calls with foldable JSON, and CPU, memory and dropped frames.

![Network calls with a JSON response](images/network.png)

On Android, network calls appear when your debug build uses OkHttp `HttpLoggingInterceptor` at `BODY` level. On iOS, only the method, host, status and time are available.

## What you need

- A Mac with Apple silicon (M1 or later), macOS 11 or later
- For Android: `adb`, which comes with Android Studio
- For iOS: Xcode
- For AI features: a Claude, ChatGPT (Codex) or Gemini account. Warmup uses that service's command-line tool and helps you install it and sign in.

Intel Mac and Windows versions are not released yet. iOS has been checked on simulators, but not yet on a real iPhone. Codex and Gemini have not yet been tested with a real account.

## Install

1. Download `Warmup_x.y.z_aarch64.dmg` from [Releases](../../releases/latest).
2. Open it and drag Warmup into the Applications folder.
3. Open Warmup.

This is a test release without Apple signing and notarization, so macOS blocks it the first time. Allow it once:

1. Open Warmup and press **Done** in the warning.
2. Go to System Settings → **Privacy & Security**, scroll down to the message about Warmup, and press **Open Anyway**.

## Updates

When a new version is out, **Settings › General › Version** shows it. Press **Install** and the app updates itself and reopens. In version 0.1.0, which is only in Korean, go to **설정 › 버전** and press **설치**. Every update file is signed, and the app refuses one whose signature does not match.

## Your data

- There is no Warmup server and no Warmup account. Reports, logs and screenshots stay on your Mac.
- During a test, the AI service you chose receives what it needs to do the job, such as your scenario, the app's screens and the log lines it looks up.
- Passwords of test accounts are kept in the macOS Keychain. Warmup types them in for the AI, so they are not in the prompt or the report.

## Feedback

Found a bug or missing something? [Open an issue](../../issues/new/choose) in English or Korean. Issues are public, so remove passwords, personal data and private app screens from logs and screenshots first. The source code is not here, so pull requests cannot change the app.

## About this repository

It holds the installers and the update information, not the source code. In each release, the `.dmg` is the installer. The `.app.tar.gz`, `.sig` and `latest.json` files are for automatic updates.
