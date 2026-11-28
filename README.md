# Modrinth Collection Downloader

[![stars](https://img.shields.io/github/stars/rvnka/modrinth-collection-downloader?style=for-the-badge&logo=github&color=1bd96a)](https://github.com/rvnka/modrinth-collection-downloader/stargazers)
[![web app](https://img.shields.io/badge/web%20app-GitHub%20Pages-1bd96a?style=for-the-badge&logo=github)](https://rvnka.github.io/modrinth-collection-downloader/)

**Turn a Modrinth collection into a ZIP, right in your browser.**  
Paste a collection link, pick your Minecraft version and loader, review the files, then download one tidy ZIP.

[Try it online](https://rvnka.github.io/modrinth-collection-downloader/) · [Report an issue](https://github.com/rvnka/modrinth-collection-downloader/issues) · ⭐ the repo if it saved you time

Minecraft modpack downloader · Modrinth collection to ZIP · Fabric / Forge / NeoForge / Paper mod downloader.

## Why use it

- One link in, one ZIP out. Folders like `mods/`, `shaderpacks/` and `resourcepacks/` are sorted for you.
- Required and optional dependencies are included, de-duplicated and cycle-safe.
- Filters for project type, release channel and **client / server side**, perfect for server-only packs.
- See why a project was skipped, untick anything you don't want, then download.
- Every file is checked against Modrinth's SHA-512 before it is saved.
- Export a CSV report or share a prefilled link: `?collection=…&version=…&loader=…`.

## Quick start

1. Open the [web app](https://rvnka.github.io/modrinth-collection-downloader/) or the `index.html` file.
2. Paste a collection ID or `modrinth.com/collection/...` URL, choose version + loader, hit **Fetch Collection**.
3. Review the list, then **Download as ZIP** or **Download All**.

## Host it yourself

Upload `index.html`, `style.css` and `script.js` to any static host. For GitHub Pages: **Settings → Pages → Source: Deploy from a branch → `main` / root**. No build step and no dependencies.

The UI is styled after Minecraft Java Edition. It uses [VT323](https://fonts.google.com/specimen/VT323) (SIL Open Font License) from [Bunny Fonts](https://fonts.bunny.net); to use system fonts only, remove the two `fonts.bunny.net` `<link>` tags and the matching `style-src` / `font-src` entries in `index.html`. All other visuals are plain CSS.

## Known limits

- Public or unlisted collections only; private ones need authentication.
- Very large ZIPs are built in memory, so use **Download All** if your browser struggles.
- Cannot detect compatibility conflicts between mod versions.

---

Not affiliated with, endorsed by, or sponsored by Modrinth or Mojang. Attribution required; non-commercial use only. Content belongs to its respective owners.
