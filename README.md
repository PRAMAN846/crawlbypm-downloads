# Crawling Croc: downloads

Formerly **Crawl by PM**. Already installed? Install the new version, then delete the old "Crawl by PM" app: your saved crawls and settings move over automatically.

Technical SEO crawler for Mac and Windows: raw vs JavaScript-rendered audits, 200+ checks, works with Claude, Codex and ChatGPT desktop apps.

This repository only holds the installers. Get the newest version here:

| Platform | Download |
|---|---|
| Mac (Apple Silicon: M1, M2, M3, M4) | [Crawling-Croc-mac-arm64.dmg](https://github.com/PRAMAN846/crawlbypm-downloads/releases/latest/download/Crawling-Croc-mac-arm64.dmg) |
| Windows 10/11 (64-bit) | [Crawling-Croc-windows-x64.exe](https://github.com/PRAMAN846/crawlbypm-downloads/releases/latest/download/Crawling-Croc-windows-x64.exe) |

What's new in each version: [Releases](https://github.com/PRAMAN846/crawlbypm-downloads/releases).

**Mac, first launch (once):**
1. Open the `.dmg` and drag **Crawling Croc** into **Applications**.
2. Open the app. macOS says it can't verify the developer: click **Done**.
3. Open **System Settings → Privacy & Security**, scroll down to **Security** and click **Open Anyway** next to Crawling Croc, then confirm with your password.

From then on it opens normally. (The app isn't signed with an Apple Developer certificate yet.)

If macOS ever says the app "is damaged", run this in Terminal, then open it again:
```
xattr -cr "/Applications/Crawling Croc.app"
```

**Windows:** if "Windows protected your PC" appears, click **More info → Run anyway**.
