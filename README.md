<p align="center">
  <a href="README-fa.md" lang="fa">راهنمای فارسی</a> · <strong>English</strong> · <a href="https://jinx.metora.ir">Jinx</a>
</p>

![Jinx over an illustrated mountain observatory at night](screenshots/hero.webp)

<p align="center" dir="ltr">
  <a href="chunks/newtab-BjpSpWe1.js"><code>JavaScript</code></a> ·
  <a href="chunks/ui-tOqh0H6X.js"><code>React</code></a> ·
  <a href="assets/newtab-Byr0eZm0.css"><code>Tailwind CSS</code></a> ·
  <a href="newtab.html"><code>HTML</code></a> ·
  <a href="manifest.json"><code>Manifest V3</code></a> ·
  <a href="#connect-an-ai-model"><code>Jinx AI</code></a>
</p>

# Jinx for your new tab

See today’s date in the Persian calendar, pick a task and start a 25-minute timer. Jinx puts the tools you choose on the page you see when you open a tab. The interface is in Persian and reads right to left.

[Jinx 2.0.25 release notes (فارسی)](RELEASE_NOTES.md) · [Install](#install) · [Set up the dashboard](#set-up-the-dashboard) · [Connect an AI model](#connect-an-ai-model) · [Get the wallpaper](screenshots/moonrise.webp)

![Persian dashboard with the clock, search and weather above a calendar, Pomodoro timer, tasks and exchange rates](screenshots/newtab.webp)

*Jinx 2.0.25 with the glass theme and Moonrise wallpaper. The screenshots use a demo profile and sample weather and market data.*

## What’s new in Jinx 2.0.25

Your current wallpaper stays on screen until the full image is ready. Your profile photo survives a reload, and saving your own username no longer triggers a duplicate-name error.

[Release notes and 4K test (فارسی)](RELEASE_NOTES.md) · [Profile](screenshots/profile.webp) · [AI assistant](screenshots/assistant.webp)

## Install

This repository contains the [9.0.0 build](manifest.json). These steps are for desktop browsers that support unpacked Manifest V3 extensions.

1. Choose **Code → Download ZIP** on GitHub. Extract the archive to a folder you plan to keep.
2. Open the **Extensions** menu in your browser and choose **Manage extensions**.
3. Enable **Developer mode** and choose **Load unpacked**. Select the extracted folder containing `manifest.json`.
4. Open a new tab. If another extension has taken over the page, disable its new-tab override and try again.

**Updating an unpacked copy**  
Back up your existing folder, replace its contents in place and click **Reload** on the Jinx extension card. Open a fresh tab to see the update.

## Set up the dashboard

- **Focus on one task.** Open «چیدمان ویجت‌ها» in the bottom bar. Place «تسک‌ها» next to «پومودورو» and press play to start a focus session.
- **Plan your day.** Keep the Persian calendar and weather in view. Add the currency widget if you follow the dollar, euro or gold. Online widgets need a connection to their data services.
- **Use this background.** Save [Moonrise at its original size](screenshots/moonrise.webp). In «تنظیمات» open «تصویر زمینه‌ها» and choose the file under «تصویر سفارشی». Open «ظاهری» to change the theme, typeface and tab title.

![Persian font previews in the light theme on Jinx 2.0.25](screenshots/appearance.webp)

## Connect an AI model

**In Jinx 2.0.25**, select the sparkles near the middle of the bottom bar. Enter your personal Jinx API key and choose «بررسی کلید و دریافت مدل‌ها» to load the models available to your account.

![Jinx AI connection screen with an empty API key field and a button to check the key and load models](screenshots/assistant.webp)

**In the 9.0.0 repository build**, open **تنظیمات ← هوش مصنوعی**. Enter your API key from [Jinx](https://jinx.metora.ir), choose a model available to your account and click «ذخیره تنظیمات». Use «تست اتصال» to check the connection before opening the AI widget. Model availability and credit depend on your account.

**Choose a model in 9.0.0**

The [AI settings](chunks/setting-DH2tuQZK.js) offer three presets. The default is `jinx-1-air`. You can also select `jinx-0.5-god` or `jinx-3-legion`. If a model fails to respond, check that your account has access to that model.

**Try the assistant**

- “Group my open tabs by topic and show me the list. Keep every tab open.”
- “Find the astronomy article I have open and summarize its three main points.”

Choose a model that supports browser tools for these requests. Depending on the task, the assistant may send tab titles, URLs or page text to the model service. Try it on public pages first.

## Inside the extension

The [HTML entry page](newtab.html) loads JavaScript and CSS when you open a tab. The [dashboard](chunks/newtab-BjpSpWe1.js) renders widgets with React, sends chat requests to the AI API and displays replies as they stream in. [Tailwind CSS](assets/newtab-Byr0eZm0.css) controls layout and styling. The [background service worker](background.js) handles extension messages and caching.

## Permissions and privacy

Review [manifest.json](manifest.json) before installing. Jinx requests storage, search, tabs, scripting, active-tab access and access to HTTP and HTTPS sites. Bookmarks, tab groups and identity are optional permissions. Check which service is selected before entering a key. Keep keys, private messages and personal details out of screenshots and issue reports.

For a bug report, include your browser version, the Jinx version, the steps you took and what appeared on screen.

---

Based on [Widgetify](https://widgetify.ir/) · [Repository license](LICENSE)

made with ❤️ by [BKarimi1390](https://github.com/BKarimi1390) and [sirbnl](https://github.com/SirBNL)
