<p align="center">
  <img src="assets/images/logo-white-bg.jpg" alt="prodwok logo" width="96" />
</p>

# prodwok

**One calm workspace. Zero cloud lock-in.**

Windows, macOS & Linux · 100% Offline

Tasks, Pomodoro, Kanban boards, Calendar, Habits, Expenses, Rich Notes, Whiteboard, and 11 Mini Tools - bundled into one fast, local-first desktop app.

**[Download prodwok](#download-for-your-os)** · Free · [Windows](#windows) · [macOS](#macos) · [Linux](#linux) · No account required

Website: [www.prodwok.com](https://www.prodwok.com/)

![The prodwok dashboard](assets/screenshots/light/dashboard-1024.webp)

## Contents

- [Workspace](#workspace)
- [Notes, finances & everyday tools](#notes-finances--everyday-tools)
- [Get prodwok on Microsoft Store](#get-prodwok-on-microsoft-store)
- [Download for your OS](#download-for-your-os)
- [Questions](#questions)
- [Need help with prodwok?](#need-help-with-prodwok)
- [Support the Developer](#support-the-developer)
- [More from prodwok](#more-from-prodwok)
- [Blog](#blog)
- [Privacy Policy](#privacy-policy)
- [About this repository](#about-this-repository)

## Workspace

### Protect your uninterrupted focus blocks

*Deep Focus · Zen Mode*

Timestamp-synced Pomodoro intervals with built-in Brown Noise, Rain, and Static — enter deep work without opening a single browser tab.

**Deep Work Sprint:** 25m Focus · 5m Break · Auto-logged

### Act at the speed of thought

*Zero Friction*

Capture tasks, start a timer, or jump anywhere with <kbd>Ctrl + K</kbd> so momentum never stalls.

| Jump to module or action… | Key |
|---|---|
| Start 25m Deep Focus | <kbd>P</kbd> |
| Quick Add Priority Task | <kbd>Q</kbd> |
| Open Today's Schedule | <kbd>G</kbd> |

### Focus on what moves the needle

*Clarity First*

Natural-language quick add, priorities, and an Eisenhower Matrix keep urgent noise out of your deep work.

Do First · Schedule · Delegate · Eliminate

### Visual flow from backlog to done

*Execution*

Drag-and-drop Kanban columns, calendar timelines, and 1-click meeting action items keep projects shipping.

To Do → Doing → Done

### Turn daily habits into streaks

*Consistency*

Daily habit check-ins, pinned countdowns, and 7-day focus analytics show your compounding progress.

### Zero Feeds · Zero Telemetry · 100% Offline

Your entire workspace lives privately on your own machine with instant JSON backup & restore.

15 Connected Modules · 0 Accounts · Local-First Storage

## Notes, finances & everyday tools

Everything else you need alongside your daily workflow — zero extra apps required.

### Notes, Meeting Notes & Journal

*Writing*

Rich editor with underline (<kbd>Ctrl+U</kbd>), checklists, tables, Markdown export, and 1-click action items.

### Expenses & PDF Statements

*Finance*

Track income and monthly budgets with daily cashflow charts and export styled PDF statements.

### Whiteboard & Read Later

*Visual & Reading*

Sketch diagrams on a local canvas and organize saved links with automatic site icons.

### 11 Built-in Offline Mini Tools

No external websites or ads

- Calculator
- World Clock & Solar Map
- QR Code (PNG / SVG)
- Password Generator
- Unit Converter
- Number Base
- Markdown Preview
- JSON Beautifier
- XML Beautifier
- Regex Tester
- Encoder / AES Crypto

## Get prodwok on Microsoft Store

*Now on Microsoft Store*

Install officially from the Microsoft Store with automatic updates and Microsoft-signed verification — no SmartScreen prompts, 100% free and offline.

**[Get it from Microsoft Store](https://apps.microsoft.com/detail/9n223k13sdw4?hl=en-US&gl=IN)**

Windows 10 & 11 · Verified Publisher · Microsoft Signed · IARC 3+ · Zero SmartScreen

*prodwok: Shayan Saha · Productivity · Free*

## Download for your OS

Choose Windows, macOS, or Linux — 100% free, local-first, and offline.

| System | Works on | Download | Video guide |
|---|---|---|---|
| **Windows** | 10 & 11 · x64 | [Download for Windows](https://github.com/prodwok/prodwok-site/releases/download/1.3.0/prodwok-setup.exe) (89.9 MB) | [Watch the Windows guide](https://www.youtube.com/watch?v=mv8kQTsHGgU&t=13s) |
| **macOS** | Apple Silicon & Intel | [Download for macOS](https://github.com/prodwok/prodwok-site/releases/download/1.3.0/prodwok-1.3.0-mac.zip) (.zip) | [Watch the macOS guide](https://www.youtube.com/watch?v=mv8kQTsHGgU&t=104s) |
| **Linux** | x64 & ARM64 | [Download for Linux](https://github.com/prodwok/prodwok-site/releases/download/1.3.0/prodwok-1.3.0-linux.zip) (.zip) | [Watch the Linux guide](https://www.youtube.com/watch?v=mv8kQTsHGgU&t=174s) |

**Local-first storage:** Saves to `Documents\.prodwok\prodwok-data.json` (or any custom folder / IndexedDB) with 1-click JSON backup & restore.

### Windows

Get automatic updates and Microsoft-signed verification via the Microsoft Store, or use the offline setup package.

**Installing prodwok on Windows**

1. Open `prodwok-setup.exe` from your browser downloads once it finishes.
2. **First-time Windows prompt:** SmartScreen may ask to confirm new independent apps. Click **More info** → **Run anyway** to install, or verify the installer with the checksum below.

Windows Offline SHA-256:

```
0A0223B01A98906B71F725C7CD49DAB176F346C5E12D95C1DDAD520C9F756D4D
```

### macOS

Self-contained native Mac zip launcher — zero Node.js or Gatekeeper prompts. Includes a one-time background service script or Terminal launch.

**Installing prodwok on macOS**

1. Unzip the downloaded archive and open Terminal inside the folder:

   ```bash
   unzip prodwok-1.3.0-mac.zip && cd prodwok-mac
   ```

2. Option A — Install once as a background service (auto-starts on login), then open http://127.0.0.1:47291/ anytime:

   ```bash
   bash install-service.sh
   ```

3. Manage the macOS background service later (start/restart or stop):

   ```bash
   launchctl kickstart -k gui/$(id -u)/com.prodwok.server
   ```

4. Option B — Or run directly in Terminal without installing a service (opens browser automatically):

   ```bash
   bash start-prodwok.sh
   ```

### Linux

Standalone Linux binary zip with automatic free-port selection, browser launch, and a one-command `systemd` service installer.

**Installing prodwok on Linux**

1. Unzip the downloaded archive and open Terminal inside the folder:

   ```bash
   unzip prodwok-1.3.0-linux.zip && cd prodwok-linux
   ```

2. Option A — Install once as a systemd service, then open http://127.0.0.1:47291/ anytime:

   ```bash
   bash install-service.sh
   ```

3. From then on, start, stop, or check status with systemctl:

   ```bash
   sudo systemctl start prodwok
   ```

4. Option B — Or run directly in Terminal without systemd (opens default browser automatically):

   ```bash
   bash start-prodwok.sh
   ```

## Questions

### Does prodwok require an internet connection or account?

No. Once installed, prodwok runs 100% offline on Windows, macOS, and Linux with zero sign-up, telemetry, or cloud lock-in.

### Where is my data stored?

By default, prodwok writes to `Documents\.prodwok\prodwok-data.json` on Windows, macOS, and Linux — or any custom folder or local IndexedDB you choose.

### How do I install prodwok on Windows, macOS, or Linux?

On Windows, install from the Microsoft Store or run `prodwok-setup.exe`. On macOS and Linux, unzip the release archive and run `bash install-service.sh` (or `bash start-prodwok.sh`) in Terminal.

### Can I export and back up my prodwok data?

Yes. You can export and restore full JSON backups anytime, plus export Notes as Markdown and Expenses as styled PDF statements.

## Need help with prodwok?

Report a bug, request a feature or ask a question. It takes about 2 minutes, and you don't need an account.

**[Open the support form](https://forms.gle/fKiSjgouzwykudPN8)**

Prefer email? [prodwok.support@gmail.com](mailto:prodwok.support@gmail.com)

## Support the Developer

**Thank you for using prodwok!**

If prodwok helps you stay focused and organized, you can support it online via Razorpay (cards, UPI, and international payments).

**[Support via Razorpay](https://razorpay.me/@prodwok)** · Cards, UPI & International

Contact: [prodwok.support@gmail.com](mailto:prodwok.support@gmail.com)

## More from prodwok

### Meet Purrr, your desktop cat

<img src="assets/images/purrr.webp" alt="Purrr, a black cat" width="120" />

It watches your mouse. Free for Windows.

A black cat that sits behind your desktop icons and follows your mouse with its eyes. [Download Purrr](https://github.com/prodwok/purrr/releases/download/v1.0.0/purrr.zip)

### Other projects

- [sizefoto](https://sizefoto.prodwok.com/): resize photos to any KB limit
- [Learning Lab (Beta)](https://learninglab.prodwok.com/): free browser labs for Linux, Git, Python and more

### Follow

[Instagram](https://instagram.com/getprodwok) · [YouTube](https://youtube.com/@prodwok) · [X](https://x.com/getprodwok) · [Threads](https://www.threads.com/@getprodwok) · [Bluesky](https://bsky.app/profile/prodwok.bsky.social)

## Blog

**Notes on focus & productivity**

Practical ideas for planning your day, protecting deep work, and building habits that stick.

### [How to Learn Anything: Read First, Watch Second, Then Do](https://www.prodwok.com/blog/how-to-learn-anything.html)

December 27, 2026 · 5 min read

Read the documentation first, watch a video second, then do. A simple six-step way to learn any skill, with examples from Python and guitar.

<details>
<summary>Read article</summary>

### How to Learn Anything: Read First, Watch Second, Then Do

December 27, 2026 · 5 min read · by Shayan Saha

![Dozens of open books laid side by side](assets/images/blog/learn-books.webp)

Most of us start learning something new by pressing play. Two hours of video later it all felt clear. Then we open a blank page and nothing comes out.

The hack is to change the order. **Read the documentation first, watch a video second, and spend at least half your time doing.** The documentation gives you a map. The video shows you the movement. Doing is what makes it yours.

Two examples run through this article: learning Python, which happens mostly in your head, and learning guitar, which happens mostly in your hands. The same six steps work for both.

#### Aim: pick something small enough to finish

"Learn guitar" has no finish line, so you never know what to do next. Swap the subject for one small result you could show somebody two weeks from now. That result decides what you need to read. Even better, it decides what you can skip.

Write it as a sentence: **"In two weeks I can ___ without help."** If you can't picture yourself doing it, it is still too big. Cut it in half.

**Python:** In two weeks I can write a script that renames every file in a folder.

**Guitar:** In two weeks I can play one three-chord song from start to finish.

![A person on a mountain path, walking toward a distant peak](assets/images/blog/learn-path.webp)

#### Read: the documentation comes first

Documentation is whatever the people who know the subject wrote to explain it: official docs, a user manual, a textbook chapter, a grammar guide. Don't read it like a novel. Give it 20 minutes and look for three things.

- **The words.** Note the five to ten terms that keep coming back.
- **The shape.** Read the headings. What are the main parts?
- **The first example.** Find the smallest thing that works.

You aren't trying to memorize anything yet. You want to know what exists, so you know where to look later. It also makes the next step easier, because a video is much simpler to follow once you know the words.

**Python:** Open the [official tutorial](https://docs.python.org/3/tutorial/). Read the introduction to numbers, text and lists, and type out the examples. Leave classes for later.

**Guitar:** Learn to read a chord diagram and tab from the opening pages of a beginner's book. Then look up G, C and D.

![An open reference book and a notebook with a pen, in front of a bookshelf](assets/images/blog/learn-docs.webp)

#### Watch: one video, with one question

Some things are hard to put into words: rhythm, an accent, the angle of a hand, the way an expert moves around a screen. That is what video is for.

Pick **one video, not a playlist**, about the thing you just read. Before you press play, write down one question you want it to answer. Pause after each step and do it yourself. Stop when you have your answer.

Watching a skilled person feels like learning, so be careful with that feeling. In a [2019 study of college students](https://doi.org/10.1073/pnas.1821936116), those in active classes learned more than those in lectures, yet felt they had learned less.

**Python:** Watch someone build a small script. Your question: "What do they do when they hit an error?"

**Guitar:** Watch a G to C chord change. Your question: "Which finger moves first?" With physical skills, keep the reading short and get here sooner.

![Headphones resting on an open laptop](assets/images/blog/learn-video.webp)

#### Documentation or video? A quick rule

Once you get going, you will switch between the two all the time. Ask yourself whether you need to **look something up**, or to **see or hear it done**.

- **You forgot the order of a formula's inputs.** Open the documentation. It is searchable, so it takes seconds.
- **Your chord buzzes and you don't know why.** Open a video. You need to see where the fingers go.
- **You want to know what a tool can do before you choose it.** Open the documentation. The contents page shows you in about a minute.
- **You can read a foreign word but can't say it.** Open a video. You need to hear it.

![Hands forming a chord on an acoustic guitar](assets/images/blog/learn-practice.webp)

#### Do: half your time belongs here

Close the documentation and the video, and make the smallest version of your result. Go in three passes: **copy it once, change one thing, then rebuild it from a blank page.** The third pass is where you find out what you really know.

You will get stuck, and that is useful. Being stuck tells you exactly what to look up. Try for 15 minutes on your own. Then go back to the documentation with one specific question, get the answer, and come straight back.

**Python:** Print the name of every file in a folder. Then rename one. Then rename them all. You can warm up in our free [Python lab](https://learninglab.prodwok.com/prodwok-python-lab/index.html).

**Guitar:** Change between two chords for a minute, slowly. Then add the third. Then play along with the song.

##### If you have one hour

- **Read:** 12 min
- **Watch:** 9 min
- **Do:** 30 min
- **Recall:** 9 min

A starting point, not a rule. If you need more reading, take it from watching.

#### Recall: close everything and write

Rereading feels productive because the page looks familiar. Familiar isn't the same as known. Instead, close everything, **write down what you remember**, and only then check what you missed.

In a [2006 experiment](https://doi.org/10.1111/j.1467-9280.2006.01693.x), students who tested themselves remembered far more a week later than students who read the text again. The rereaders were the more confident group.

Then spread it out. [Several short reviews](https://doi.org/10.1037/0033-2909.132.3.354) on different days beat one long session. A simple schedule is the next day, then after three days, a week, two weeks and a month.

**Python:** Write a loop over a list from memory. Run it. Did it work the first time?

**Guitar:** Play the three chords without the diagram. Then name each one.

![Hands writing in a notebook beside a cup of coffee](assets/images/blog/learn-recall.webp)

#### Explain: find the gap by teaching it

Explain what you learned in plain words to a friend, a colleague or an empty chair. Leave out the jargon. The moment you hesitate, or hear yourself say "it just works", **you have found the gap.**

Go back to the documentation for that gap only. Then choose the next small result and go round again. Learning is a loop, not a ladder, so you can step back in wherever you need to.

**Python:** Explain a loop to someone who has never coded.

**Guitar:** Show someone how to hold a G chord and what makes it buzz.

![A hand drawing a flow diagram on a whiteboard](assets/images/blog/learn-explain.webp)

#### Your first week

Half an hour a day is enough to go round the loop once.

- **Day 1:** Write your goal. Read the documentation for 20 minutes.
- **Day 2:** Write what you remember. Watch one video with one question.
- **Day 3:** Copy the smallest version. Change one thing.
- **Day 4:** Look up only what blocked you. Keep building.
- **Day 5:** Rebuild it from a blank page.
- **Day 6:** Explain it to someone. Fix the gap you find.
- **Day 7:** Test yourself. Choose the next small result.

A plan without a time slot is easy to skip, so put each day in your calendar. In **prodwok** you can plan the week in Calendar, start a Pomodoro for each session and keep your recall pages in Notes. It works offline and your data stays on your device.

![The prodwok calendar with a plan and tasks for the day](assets/screenshots/light/calendar-1024.webp)

![The prodwok calendar with a plan and tasks for the day](assets/screenshots/dark/calendar-1024.webp)

#### The short version

Aim for one small result. Read the documentation for the words, the shape and the first example. Watch one video with one question in mind. Then close both and do it: copy it once, change one thing, rebuild it from a blank page. Test your memory on different days, and explain it to someone to find what is missing.

Then pick the next small result, and start again.

Pick your small result and read for 20 minutes today.

[Download prodwok](#download-for-your-os)

Photos: StockSnap (CC0).

</details>

## Privacy Policy

Also at [www.prodwok.com/privacy.html](https://www.prodwok.com/privacy.html).

<details>
<summary>Read the Privacy Policy</summary>

Effective Date: December 24, 2026

**prodwok** is built as an offline-first, local-first productivity app. Your tasks, notes, finances, and personal workspace stay on your own device — never on our servers.

#### 1. Information We Do Not Collect

The prodwok app does **not** require an account, login, or internet connection to run, and it does **not** collect, transmit, rent, or sell any personal data. Specifically, the desktop app and the Android app have:

- No user registration, email tracking, or profile accounts
- No analytics, usage telemetry, keystroke logging, or crash-reporting trackers
- No cloud sync servers or third-party advertising SDKs

Messages you choose to send us through the support form are covered in section 5.

#### 2. Local Data Storage on Your Device

Everything you create in prodwok — including To-Do tasks, Pomodoro focus sessions, Kanban boards, calendar plans, habits, countdowns, expense records, journal entries, notes, meeting notes, whiteboard drawings, saved bookmarks, and app settings — is stored exclusively on your device:

- **Folder workspace (default):** Stored as a local JSON file at `Documents\.prodwok\prodwok-data.json` (or any custom folder you pick), with only the chosen folder path saved in `~/.prodwok-workspace.json`.
- **Local IndexedDB mode:** Stored inside the app’s local IndexedDB database on your computer if you choose browser-style local storage.
- **Android app:** Stored in the app’s private storage on your phone (an IndexedDB database inside the app). Other apps cannot read it. Uninstalling the app or clearing its storage deletes it.
- **Manual exports:** JSON backups, Markdown notes, and PDF expense statements are created only when you explicitly export them. On Android, an export opens the system Share sheet and goes only to the app or place you pick.

#### 3. Optional Network Requests & External Links

While prodwok operates 100% offline, a few optional user-initiated features interact with external services when your device is online:

- **Read Later website icons (desktop app only):** When you view bookmarks saved in the Read Later module, the desktop app may request the website’s favicon icon using Google’s favicon lookup (`google.com/s2/favicons`) for the domain you saved. No tasks, notes, or personal details are shared. The Android app never makes this request.
- **Android permissions:** The Android app asks to show notifications so Pomodoro alerts can reach you; Android schedules them on your phone and nothing is sent to a server. It also uses vibration for a short tap when you long-press an item.
- **External links & voluntary support:** Clicking a saved bookmark or choosing *Support via Razorpay* (not available in the Android app) opens your system web browser outside the app. Any voluntary payment is processed directly by Razorpay under Razorpay’s own privacy policy; prodwok never receives or stores your card, UPI, or banking information.

#### 4. This Website (www.prodwok.com)

This website does not use advertising cookies or third-party analytics trackers. It only saves your selected display theme (`light`, `dark`, or `system`) in your browser’s `localStorage` (`prodwok-website-theme`). Static hosting and installer downloads are served through GitHub Pages and GitHub Releases, which may process standard HTTP server logs (such as IP address and user agent) under GitHub’s privacy statement.

#### 5. Support Form

If you choose to contact us through our [support form](https://forms.gle/fKiSjgouzwykudPN8), we receive the details you submit, such as your name, email address (both optional) and message. We use them only to respond and improve prodwok. The form is hosted by Google Forms, so Google processes your submission under its own privacy policy. The prodwok app does not send this information automatically.

#### 6. Children’s Privacy

Because the prodwok app collects no personal information and creates no user accounts, we do not knowingly collect personal data from children under 13 (or the minimum age required in your region).

#### 7. Your Control & Data Deletion

You own 100% of your data. At any time you can export a full JSON backup from Settings, switch or reset your workspace folder, or permanently delete all local data by removing the `Documents\.prodwok` folder (and `~/.prodwok-workspace.json`) and uninstalling the app. On Android, uninstall prodwok or clear its storage in **Settings › Apps › prodwok › Storage** to delete everything.

#### 8. Changes & Contact

If this Privacy Policy is updated, the revised version and new effective date will be posted on this page. For any privacy questions, contact developer **Shayan Saha** at [prodwok.support@gmail.com](mailto:prodwok.support@gmail.com).

</details>

## About this repository

This is the source of [www.prodwok.com](https://www.prodwok.com/), a static site served by GitHub Pages. The app installers are in its [releases](https://github.com/prodwok/prodwok-site/releases). Site changes are listed in [CHANGELOG.md](CHANGELOG.md).

```
index.html, blog.html, privacy.html, 404.html   pages (their location is their public URL)
blog/                                           blog posts
assets/css/                                     styles.css
assets/js/                                      app.js
assets/images/                                  logos, wordmark, share banner, blog photos
assets/screenshots/{light,dark}/                app screenshots
assets/fonts/                                   self-hosted fonts
CNAME, robots.txt, sitemap.xml, site.webmanifest   must stay at the root
```

---

Offline desktop productivity app. Your data stays on your device.

© 2026 prodwok. Made by Shayan Saha. [prodwok.support@gmail.com](mailto:prodwok.support@gmail.com)
