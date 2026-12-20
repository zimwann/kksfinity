# KKSFinity

TikTok LIVE tools for Malaysian creators, by Kampung Kita Store (KKS): gift alerts, sounds, comment reading, goals, games and overlays for OBS.

This repository holds the **downloads** and the **language files**. The app's source code is not published.

## Download

**[Download KKSFinity-Setup.exe](https://github.com/zimwann/kksfinity/releases/latest/download/KKSFinity-Setup.exe)** (Windows 10 or 11, 64-bit)

The installer has no publisher signature yet, so Windows may show "Windows protected your PC". Click **More info**, then **Run anyway** if you downloaded it from this page.

The app checks this page for new versions and can install them when you close it. You can turn that off in **Settings & presets**.

Need help? Join the [KKSFinity Discord server](https://discord.gg/yyjVzbHU3j).

KKSFinity is not an official TikTok product and is not affiliated with TikTok.

## Help translate

Each language is one JSON file: `en.json` is English, `bm.json` is Bahasa Melayu.

1. Copy `en.json` to a new file named with a short code, such as `ta.json` or `zh.json`.
2. Set `_name` to the name shown in the app (`தமிழ்`) and `_code` to the standard language code (`ta`), which is used for dates.
3. Translate the text on the right. Never change the keys on the left.
4. Open a pull request. Accepted languages are included in the next version.

A file doesn't have to be complete. Missing text is shown in English, and the app shows how much is translated.

### Placeholders

Keep words in curly brackets, such as `{name}` or `{version}`, exactly as they are. The app replaces them.

The exceptions are keys starting with `preset.`, `action.`, `gifts.` and `rules.` that contain viewer placeholders. Those accept English or Malay names: `{name}`/`{nama}`, `{gift}`/`{hadiah}`, `{count}`/`{jumlah}`, `{coins}`/`{syiling}`, `{comment}`/`{komen}`, `{username}`, `{rm}`.

Texts starting with `preset.` must all be different from each other within a file.

### Try it in the app

In KKSFinity, open **Settings & presets** and click **Open language folder**. Put your file there, then click **Reload languages**. Files in that folder replace the built-in text.
