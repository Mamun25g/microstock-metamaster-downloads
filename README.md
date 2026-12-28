<p align="center">
  <img src="assets/metamaster-icon.svg" alt="Microstock Metamaster icon" width="120" />
</p>

<h1 align="center">Microstock Metamaster</h1>

<p align="center">
  Windows desktop app for microstock contributors — AI metadata generation,
  batch processing, image conversion and FTP upload in one place.
</p>

<p align="center">
  <a href="https://github.com/Mamun25g/microstock-metamaster-downloads/releases/latest">
    <img src="https://img.shields.io/github/v/release/Mamun25g/microstock-metamaster-downloads?label=latest%20release" alt="Latest release" />
  </a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11%2064--bit-blue" alt="Platform: Windows 10/11 64-bit" />
</p>

## Download

### ⬇️ [Download the latest version](https://github.com/Mamun25g/microstock-metamaster-downloads/releases/latest)

Direct installer for the current stable release, **v1.0.14**:

**[Microstock-Metamaster-Setup-1.0.14.exe](https://github.com/Mamun25g/microstock-metamaster-downloads/releases/download/v1.0.14/Microstock-Metamaster-Setup-1.0.14.exe)**

- Requires **Windows 10 or 11 (64-bit)**.
- The installer is not code-signed yet, so Windows SmartScreen may show a warning.
  Click **More info → Run anyway** to continue.
- **Auto-update is built in** — once installed, new versions are offered inside the app.

## Features

- **AI metadata generation** — Gemini-powered title, description, keywords and
  category for your stock files.
- **Batch intake with live queue** — add files by folder, drag & drop, or watch
  folder; rows appear immediately and generation starts as previews become ready.
- **Metadata editor + quality check** — review and fix generated metadata
  before you embed or export it.
- **Embed metadata into copies** — your original files are never changed.
- **Marketplace CSV export** — ready-to-upload CSV files for stock marketplaces.
- **One-click upload packs** — ZIP packages for submission, including
  Depositphotos ZIPs.
- **Reverse prompts** — generate an AI image prompt from an existing image.
- **Convert tool** — convert JPG, PNG, WebP, TIFF, SVG, EPS, AI and PSD to
  JPEG, PNG or WebP, with scaling (0.5×–4×) and metadata copied across.
- **FTP upload manager** — FTP, FTPS and SFTP uploads with marketplace presets,
  per-file progress, retry and cancellation.
- **Dashboard + usage stats** — see your generation activity at a glance.
- **History and backup** — keep track of past batches and back up your work.

## Supported formats

| Type | Formats |
| --- | --- |
| Images | JPG, JPEG, PNG, WebP, TIFF |
| Vector / design | EPS, AI (PDF-compatible), SVG, PSD |
| Video | MP4, MOV |

## Good to know

- **EPS/AI rendering needs [Ghostscript](https://ghostscript.com/releases/gsdnld.html)**
  installed on your PC for previews and conversion.
- **AI files must be PDF-compatible** — in Adobe Illustrator, save with
  *"Create PDF Compatible File"* ticked.
- **Bring your own Gemini API key** — metadata generation runs on your own key.
- **3-day free trial** — sign up in the app and the trial starts automatically,
  no approval needed.
- **Originals are never changed** — metadata is embedded into copies, and
  Convert always writes new files.

## What's new in v1.0.14

- **Uninstall removes everything** — the app, settings, saved API key,
  history and cache. Updating to a new version still keeps all your
  settings and data
- **Automatic temp cleanup** — temporary files from Convert and uploads
  are removed, including old leftovers when the app starts
- **Preview cache capped at 200 MB** — EPS/AI previews are stored small
  and the cache no longer fills your PC storage; existing oversized
  cache is cleaned automatically

## About this repository

This repository contains the official Windows installer downloads and
auto-update files for Microstock Metamaster. The application source code is
maintained in a separate private repository.
