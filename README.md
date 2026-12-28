<p align="center">
  <a href="README-fa.md" lang="fa">راهنمای فارسی</a> · <strong>English</strong> · <a href="https://jinx.metora.ir">Jinx</a>
</p>

![Jinx over an illustrated mountain observatory at night](screenshots/hero.webp)

# Jinx for your new tab

See today’s date in the Persian calendar, pick a task and start a 25-minute timer. Jinx puts the tools you choose on the page you see when you open a tab. The interface is in Persian and reads right to left.

[Install](#install) · [Set up the dashboard](#set-up-the-dashboard) · [Connect an AI model](#connect-an-ai-model) · [Get the wallpaper](screenshots/moonrise.webp)

![Persian dashboard with the clock, search and weather above a calendar, Pomodoro timer, tasks and exchange rates](screenshots/newtab.webp)

*The Moonrise layout uses a transparent theme. The weather and market values in this screenshot are examples.*

## Install

This repository contains the [9.0.0 build](manifest.json). You can load the compiled extension directly.

1. Choose **Code → Download ZIP** on GitHub. Extract the archive to a folder you plan to keep.
2. Open `edge://extensions` in Microsoft Edge or `chrome://extensions` in Chrome.
3. Enable **Developer mode** and choose **Load unpacked**. Select the extracted folder containing `manifest.json`.
4. Open a new tab. If another extension has taken over the page, disable its new-tab override and try again.

**Updating an unpacked copy**  
Back up your existing folder, replace its contents in place and click **Reload** on the Jinx extension card. Open a fresh tab to see the update.

## Set up the dashboard

- **Focus on one task.** Open «چیدمان ویجت‌ها» in the bottom bar. Place «تسک‌ها» next to «پومودورو» and press play to start a focus session.
- **Plan your day.** Keep the Persian calendar and weather in view. Add the currency widget if you follow the dollar, euro or gold. Online widgets need a connection to their data services.
- **Use this background.** Save [Moonrise at its original size](screenshots/moonrise.webp). In «تنظیمات» open «تصویر زمینه‌ها» and choose the file under «تصویر سفارشی». Open «ظاهری» to change the theme, typeface and tab title.

![Appearance settings in the light theme, including the font and new-tab title](screenshots/appearance.webp)

## Connect an AI model

Open **تنظیمات ← هوش مصنوعی**. Enter your API key from [Jinx](https://jinx.metora.ir), choose a model available to your account and click «ذخیره تنظیمات». Use «تست اتصال» to check the connection before opening the AI widget. Model availability and credit depend on your account.

![AI settings with a blank key field, model choices and a connection test](screenshots/assistant.webp)

## Permissions and privacy

Review [manifest.json](manifest.json) before installing. Jinx requests storage, search, tabs, scripting, active-tab access and access to HTTP and HTTPS sites. Bookmarks, tab groups and identity are optional permissions. Check which service is selected before entering a key. Keep keys, private messages and personal details out of screenshots and issue reports.

For a bug report, include your browser version, the Jinx version, the steps you took and what appeared on screen.

---

Based on [Widgetify](https://widgetify.ir/) · [Metora](https://metora.ir) · [Repository license](LICENSE)

made with ❤️ by [BKarimi1390](https://github.com/BKarimi1390) and [sirbnl](https://github.com/SirBNL)
