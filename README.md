<p align="center">
  <img src="assets/icon.png" width="128" alt="SplitBox icon">
</p>

<h1 align="center">SplitBox</h1>

<p align="center">
  <b>One Mac. Every account. Kept apart.</b><br>
  A free multi-account manager for the social and messaging apps you use every day.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download for macOS</b></a> ·
  <a href="README.zh-CN.md">中文说明</a>
</p>

<p align="center">
  Free · macOS 12+ · Apple silicon &amp; Intel · Windows version in development
</p>

<p align="center">
  <img src="assets/screenshot-light.png" width="820" alt="SplitBox main window, By App view">
</p>

---

## Why SplitBox

Most people no longer have just one identity online. There is the work account your clients message, the personal account your family uses, the second number for a side business, and the account you run for a brand or a community. Messaging and social apps were built for one person with one account, so juggling them usually means signing out and back in, borrowing a second device, or mixing work and private life in a single inbox.

SplitBox fixes that on the Mac. It lets you run **several independent copies of the same app side by side**. Each copy is called a **Split**. Every Split signs in with its own account, keeps its own chat history and settings in its own local folder, and never touches the others.

Give each Split a name and a color that mean something to you, such as *Work*, *Personal*, *Store Support* or *Client A*, and SplitBox keeps them organized in one window and in the menu bar.

## Who it's for

- **Professionals who want a clean line between work and life.** Keep your work account and your personal account open at the same time, without notifications, contacts or files leaking from one into the other.
- **Online operators, marketers and community managers.** Run the accounts behind your stores, brands, groups and campaigns from one Mac, and see at a glance which account is which.
- **Customer acquisition and sales teams.** Handle leads and customers across several accounts and several platforms, organized the way your team works.
- **Freelancers and agencies.** Manage the accounts you look after for different clients, each one clearly named and kept separate.
- **Anyone with more than one account.** Two phone numbers, two regions, or a personal and a family account: open them together instead of switching back and forth.

## What it does

### Run multiple accounts of the same app
Create one Split or up to five at once. Each Split opens in its own window with its own sign-in, so you can stay logged in to every account at the same time.

### Mac app Splits and Web Splits
- **Mac app Splits** run a separate copy of the desktop app that is already installed on your Mac.
- **Web Splits** open the web version of a service in Google Chrome, each with its own separate Chrome profile, so cookies and sign-ins never mix.

When a service has no Mac app, or you prefer the browser, SplitBox offers the web version instead.

### Name every Split your way
Name each Split after its role (*Work*, *Personal*, *Sales 1*, *Brand Account*, *Client A*) and pick a color. The name and color follow the Split everywhere: in both views and in the menu bar. No more guessing which window belongs to which account.

### Launch original apps and web apps directly
No Splits required to get started. Open any installed Mac app or click **Open Web Version** to launch web-only services (X, Instagram, TikTok, Facebook, RedNote, Messenger) and uninstalled services (WhatsApp, Telegram, Discord, Zalo, Douyin) right in your default browser using your existing sign-in. Toggle **Add to Launcher** on the web services you use most to show them alongside your Mac apps and Splits in **By Account** and the menu bar.

### Organize by app or by account
- **By App** shows each app with its original account, current version and all its Splits underneath, staying completely clutter-free when everything is up to date.
- **By Account** shows your installed original apps, pinned web services and Splits across every app in one unified launcher, so you can think in terms of people and roles rather than apps.

### Switch in one click
See which Splits are running at a glance (a solid green dot means running). Open a Split, switch to it, close it, rename it or show it in Finder in a single click. Use **Open All** to start your whole setup at once.

### Menu bar access
SplitBox can live in the menu bar, so you can jump to any Split without opening the main window. You can also have it open at login and choose which view it starts in.

### One-click Split sync and self-healing repair
Update your original apps normally (in-app or via the App Store). SplitBox checks local versions automatically and offers one-click **Update Splits** whenever the original is newer—gracefully closing running Splits, rebuilding from your local original with automatic rollback protection, keeping chat history and sign-in data intact, and reopening every Split that was running. Background auto-update protection helps prevent Splits from being overwritten; if one ever is, SplitBox detects it and offers one-click **Repair Split**. Deleting a Split keeps its local account data intact so recreating it reconnects cleanly.

### Light, Dark or automatic
Choose **Light**, **Dark**, **System**, or **Auto by Time** with your own day and night hours. The interface is available in English and Simplified Chinese.

## Supported apps

SplitBox recognizes these apps and services. What you can create depends on the app and on what is installed on your Mac.

| App | Mac app Split | Web Split |
|---|:---:|:---:|
| WeChat | ✓ | |
| QQ | ✓ | |
| WeCom | ✓ | |
| Telegram | ✓ | ✓ |
| Discord | ✓ | ✓ |
| Signal | ✓ | |
| Douyin | ✓ | ✓ |
| Zalo | ✓ | ✓ |
| Viber | ✓ | |
| WhatsApp | | ✓ |
| Messenger | | ✓ |
| Facebook | | ✓ |
| Instagram | | ✓ |
| TikTok | | ✓ |
| X | | ✓ |
| RedNote | | ✓ |

LINE and KakaoTalk are detected and can be opened from SplitBox; Splits for them are not available yet.

Web Splits require Google Chrome. Mac app Splits require the official app to be installed first; SplitBox finds it automatically.

## Privacy

SplitBox is built to stay out of your conversations.

- **It runs entirely on your Mac.** No sign-up, no SplitBox server, no analytics, no tracking, and **no background network requests**.
- **It never reads, collects or uploads your chats.** Each Split's data stays in its own folder on your Mac.
- **When SplitBox opens the web:** only when you open a Web Split in Chrome, click **Open Web Version** in your default browser, or explicitly click a download button to visit an app's official download page. Version checks run purely locally against the apps already installed on your Mac.
- The apps you run inside Splits still connect to their own services as usual. That is between you and those services.

## Download and install

1. Download **`SplitBox-0.9.4.dmg`** from [Releases](../../releases/latest).
2. Open it and drag **SplitBox** into **Applications**.
3. Open SplitBox from Applications.

**If macOS says SplitBox can't be opened.** SplitBox is free and is not notarized by Apple yet, so the first launch may be blocked:

1. Open **System Settings → Privacy &amp; Security**.
2. Scroll down and click **Open Anyway** next to SplitBox.
3. Open SplitBox again and click **Open**.

You only need to do this once. The disk image also includes a **Can't Open? Read Me** guide with the same steps.

To check the download, compare its SHA-256 with the value listed in the release notes:

```
shasum -a 256 ~/Downloads/SplitBox-0.9.4.dmg
```

## Requirements

- macOS 12 Monterey or later
- Apple silicon or Intel Mac
- Google Chrome, for Web Splits
- The official Mac app, for Mac app Splits

## Windows

A Windows version is in development. Watch this repository (**Watch → Custom → Releases**) to be notified when it ships.

## FAQ

**Is SplitBox really free?**
Yes. It is free for personal and business use. There is no paid tier, no account and no ads.

**Is the source code available?**
No. SplitBox is free closed-source software. This repository hosts the official downloads, release notes and license.

**Will SplitBox see my messages?**
No. SplitBox only starts, organizes and syncs your local apps. Your chats are handled by each app and stored in each Split's own local folder.

**Can using Splits get my account restricted?**
Running several accounts at once is not an official feature of most of these apps, and each service has its own terms. Depending on those terms, an account may be restricted. Use SplitBox at your own discretion.

**What happens to my chats if I delete a Split?**
The Split is removed from the list, but its account data is kept on your Mac. Create the Split again and it reconnects.

**How many Splits can I create?**
You can create up to five at a time and add more later; the practical limit is mostly your Mac's free disk space. Mac app Splits of some apps make a full copy of the app, so SplitBox shows how much space they need before you create them.

## Feedback

Found a bug or have a suggestion? Open an [issue](../../issues). Please don't include account names, phone numbers or chat content in screenshots.

## Trademarks, icons and disclaimer

SplitBox is independent freeware and is not affiliated with, endorsed by, or sponsored by any third-party app or company. Third-party app names, logos and icons are displayed solely to identify the software installed on your Mac or the services you choose to open; all trademarks, logos and copyrights belong to their respective owners. SplitBox is provided free of charge, "as is", without warranty of any kind.

## License

Free to download, use and share unmodified. Decompiling, modifying, reselling or redistributing modified copies is not permitted. See [LICENSE](LICENSE).

---

<p align="center">Made by Echo Media · © 2026 Echo Media. All rights reserved.</p>
