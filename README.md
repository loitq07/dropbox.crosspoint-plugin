# Dropbox Plugin for CrossPoint

Official repository for the Dropbox plugin for CrossPoint and reTerminal Sticky e-readers.

## Overview
Browse folders and download ebooks and documents directly from your Dropbox account to your e-reader over Wi-Fi.

- **Author:** [loitq07](https://github.com/loitq07)
- **Compatibility:** CrossPoint / CrossNext firmware with Plugin API 1+
- **Supported Formats:** `.epub`, `.pdf`, `.txt`, `.mobi`, `.cbz`
- **Download Folder:** `/books/Dropbox/` (customizable via `dest_dir` in `config.json`)
- **Silent Token Refresh:** Automatically refreshes expired access tokens when configured with `refresh_token` + `config.json`.

---

## Installation

### Option 1: Via Plugin Hub (Recommended)
1. On your CrossPoint / Sticky device, go to **Settings → Plugins** (to enable plugins if not already enabled).
2. From Home, open **Plugins → Plugin Hub**.
3. Locate **Dropbox** and tap **Install**.

### Option 2: Manual Installation
Copy the `dropbox.crosspoint-plugin` folder (renamed to `dropbox`) into one of these locations on your SD card:
- `/plugins/dropbox/` *(recommended for manual copy — not hidden on PC/Mac)*
- `/.crosspoint/plugins/dropbox/`

---

## Quick Setup Guide (English)

1. **Create a Dropbox App:**
   - Go to [Dropbox App Console](https://www.dropbox.com/developers/apps) → **Create app**.
   - Choose **Scoped access** → **Full Dropbox** (or **App folder** for `/Apps/<YourApp>`).
   - Give it a unique name and click **Create app**.
   - Open the **Permissions** tab, enable **`files.metadata.read`** and **`files.content.read`**, and click **Submit**.
   - Open the **Settings** tab and note your **App key** (`client_id`) and **App secret** (`client_secret`).
2. **Get a long-lived Refresh Token (recommended):**
   - Open in your browser (replace `YOUR_APP_KEY`):
     ```text
     https://www.dropbox.com/oauth2/authorize?client_id=YOUR_APP_KEY&response_type=code&token_access_type=offline
     ```
   - Click **Continue → Allow** and copy the authorization code shown.
   - Exchange the code once via terminal:
     ```bash
     curl -X POST https://api.dropboxapi.com/oauth2/token \
       -d code=YOUR_AUTH_CODE \
       -d grant_type=authorization_code \
       -d client_id=YOUR_APP_KEY \
       -d client_secret=YOUR_APP_SECRET
     ```
     *(On Windows PowerShell, use `Invoke-RestMethod` — see full command in [`dropbox.crosspoint-plugin/README.md`](dropbox.crosspoint-plugin/README.md)).*
   - Copy `"refresh_token"` and `"access_token"` from the JSON response.
   - *(Quick test alternative: click **Generate** under OAuth 2 in App Console Settings, though that token expires after 4 hours).*
3. **Save `config.json` and `token.json` in your plugin folder** (`/.crosspoint/plugins/dropbox/` or `/plugins/dropbox/`):
   - `config.json`:
     ```json
     {
       "client_id": "YOUR_APP_KEY",
       "client_secret": "YOUR_APP_SECRET"
     }
     ```
   - `token.json`:
     ```json
     {
       "access_token": "YOUR_ACCESS_TOKEN",
       "refresh_token": "YOUR_REFRESH_TOKEN"
     }
     ```
   - **Tip (Wi-Fi upload without removing SD card):** Start **File Transfer** on the reader and open `http://crosspoint.local/files?path=/.crosspoint/plugins/dropbox` (or your device's IP) in your browser to upload both files.
4. **Use on Device:** Turn on Wi-Fi → open **Plugins → Dropbox** → browse and tap any book to download.

---

## Hướng dẫn cài đặt chi tiết (Tiếng Việt)
Xem hướng dẫn tiếng Việt đầy đủ (kèm lệnh PowerShell cho Windows, mẹo upload qua Wi-Fi và xử lý lỗi) tại [`dropbox.crosspoint-plugin/README.md`](dropbox.crosspoint-plugin/README.md).
