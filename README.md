<div align="center">

# MeraSol Apps — Downloads

**Windows installers and automatic updates for MeraSol apps.**
No source code lives here — only the files you install.

[merasol.pk](https://merasol.pk) · Support: [support@merasol.pk](mailto:support@merasol.pk)

</div>

---

## ⬇️ Download

| App | For | Windows download | Web version |
|---|---|---|---|
| **MeraDarzii** | Tailor shops — orders, measurements, payments | [**Get the latest →**](../../releases/tag/maradarzii-latest) | [darzi.merasol.pk](https://darzi.merasol.pk) |
| **MeraKarobar** | Shops — POS, stock, sales, khata | *Coming soon* | [karobar.merasol.pk](https://karobar.merasol.pk) |
| **MeraDawatNama** | — | *Coming soon* | — |
| **MeraSchool** | — | *Coming soon* | — |

> **Not sure which file?** On the release page, under **Assets**, download the
> file ending in **`Setup-<version>.exe`**. Ignore the `.blockmap` and
> `latest.yml` files — the app uses those for updates.

---

## 🛠️ Install in 3 steps

1. Click **Get the latest** for your app and download the **`…Setup-….exe`** file.
2. Open the file. If Windows shows **"Windows protected your PC"**, click
   **More info → Run anyway**. (This appears because the app is new to Windows, not because anything is wrong.)
3. Follow the installer, then open the app from the Start menu and sign in.

**Needs:** Windows 10 or 11, 64-bit, and an internet connection.

---

## 🔄 Updates are automatic

You install once. When a new version is out, the app downloads it in the
background and asks you to **restart** — that's all. You never need to come
back here to update.

---

## 🗂️ How to find a release

Every app has its own name prefix, so its releases sit together.

| Release name | What it is | Who it's for |
|---|---|---|
| `maradarzii-latest` | Always the **newest** MeraDarzii | ✅ Shops — download this one |
| `maradarzii-v1.2.3` | One exact version, kept for history | Going back to an older version |
| `maradarzii-test-latest` | Newest **test** build | ⚠️ Testing only — not for shops |
| `maradarzii-test-v1.2.3` | One exact test build | ⚠️ Testing only |

MeraKarobar will follow the same pattern (`merakarobar-latest`, …) when its
desktop app is released.

> Tip: on the [Releases](../../releases) page, type the app name (for example
> `maradarzii`) into the search box to see only that app.

---

<details>
<summary><b>For the MeraSol team: how releases are published</b></summary>

- Releases are created by each app's release script (MeraDarzii:
  `npm run desktop:release -- --target=prod --notes "What changed"` in
  `MeraDarzii/frontend`). Don't upload files by hand.
- Each publish makes a version release (`<app>-v<version>`) **and** refreshes
  `<app>-latest` with the same files. Installed apps check `<app>-latest`.
- Test builds go to `<app>-test-…` and have a separate app id, so they
  install next to the real app and never update it.
- Never delete or rename a `-latest` release: installed apps would stop
  getting updates.
- The tag prefix stays `maradarzii-` (the app's original name) on purpose:
  installed apps look for exactly that name.

</details>
