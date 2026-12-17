<div align="center">

<img src="assets/logo.png" width="112" alt="">

# Incognito Browser

**Browse like you were never here.**

No history. No cookies. No cache. Your session is wiped when you close the
browser and again when you open it, so nothing carries over. Nothing is kept
unless you save it yourself.

[**Download for Windows**](https://github.com/codershiyar/incognito-browser/releases/latest/download/IncognitoBrowserSetup.exe) &nbsp;·&nbsp;
[**Download for Mac**](https://github.com/codershiyar/incognito-browser/releases/latest/download/IncognitoBrowser.dmg) &nbsp;·&nbsp;
[**Get it on Google Play**](https://play.google.com/store/apps/details?id=com.no.history.browser) &nbsp;·&nbsp;
[**Website**](https://codershiyar.github.io/incognito-browser/)

</div>

---

## Private is the only mode there is

Other browsers hide a private mode behind a menu you have to remember to
use. This one has no other mode. Every tab, every time, without you doing
anything.

**No history to find.** Cookies, local storage, databases and the cache
are wiped, not hidden. There is no history feature to clear, because the
sites you visit are never recorded in the first place.

**Blank in the app switcher.** Open your recent apps and other browsers show
a live picture of the page you were reading. This one shows nothing.
You can still take a screenshot yourself whenever you want to. It is the
card other people see that is hidden, not your own use of the browser.

**Ads and trackers stopped.** Requests to ninety thousand known advertising
and tracking domains never leave your device. Pages come in lighter, load
faster and use less of your data. The list ships inside the app and is never
fetched over the network. On YouTube the adverts are taken out before the
video starts, also the ones in the middle of a video.

**Dark websites.** Switch it on and websites turn dark: sites with a dark
design of their own use it, and the browser darkens the rest (on a Mac, the
sites with their own dark design). Off unless you switch it on.

**Popups wait for you.** Sites that open windows on their own, or bounce you
somewhere you never asked to go, are held back and shown to you first. You
decide whether it opens.

**Cast to your TV.** Send video and audio from any page to a Chromecast, or
to a Samsung or LG over DLNA. Pages with several videos let you pick the one
you want.

**The same browser on your desktop.** Real Windows and Mac versions, not a
phone app in a window. On Windows it registers as a browser you can set as
your default; on both it opens files straight off your computer, asks where
to save each download if you want, and throws everything away when you
close it.

---

## Download

| | Version | Size | Needs |
|---|---|---|---|
| **Windows**, from the [Microsoft Store](https://apps.microsoft.com/detail/9NK6S94S6L21) | 1.1.18 | 15.2 MB | Windows 10 or 11, 64-bit |
| **Windows**, as an installer | 1.1.18 | 11.5 MB | Windows 10 or 11, 64-bit |
| **Mac**, as a disk image | 1.1.18 | 24.1 MB | macOS 12 or newer, Apple chip or Intel |
| **Android**, from [Google Play](https://play.google.com/store/apps/details?id=com.no.history.browser) | 1.1.18 | about 10 MB | Android 8.0 or newer |

Free. No account, no sign-up, no server of ours for anything to be sent to.

### The installer warns you the first time

Windows will say the publisher is unknown, because this app has no paid
signing certificate yet. Click **More info**, then **Run anyway**. Every new
program without one gets this, and it goes away as more people install it.
From the [Microsoft Store](https://apps.microsoft.com/detail/9NK6S94S6L21) there is no warning, because Microsoft signs
it there.

If you would rather be certain the file is the one published here, check it
before running:

```powershell
Get-FileHash .\IncognitoBrowserSetup.exe -Algorithm SHA256
```

It should read:

```
317437978490995ce0613554d8f87cecdf037b7f51a78c220c8e85ac675c99c2
```

The installer needs no administrator rights. It installs for your user only,
adds a Start menu entry, and uninstalls cleanly from Windows Settings.

### The Mac asks once, the first time

macOS says it cannot check the app, because it is not yet checked by Apple.
Open it once and close the message. Then open **System Settings > Privacy &
Security**, scroll down, click **Open Anyway** next to Incognito Browser and
confirm with your password. After that it opens like any other app.

To check the file first:

```bash
shasum -a 256 IncognitoBrowser.dmg
```

It should read:

```
e89c46614ea279b64dc5a96212cedddafb118f112c3da10198ce9fbc963000fa
```

To remove it later, choose **Incognito Browser > Uninstall Incognito
Browser** in the menu bar: that also takes your settings and favorites away.

---

## What it does not do

No account. No sign-up. No sync, because there is no server to sync with.
No advertising, no analytics, no crash reporting, no tracking libraries of
any kind.

Camera, microphone and location are only ever requested when a website asks
for them, and only after you allow it. Say no and the site is told no.

The full detail is in the [privacy policy](https://codershiyar.github.io/incognito-browser/privacy.html),
which is short, because there is not much to say when nothing is collected.

---

## Questions and problems

Something broken, or a site that does not work right?
[Open an issue](https://github.com/codershiyar/incognito-browser/issues) and
say which site and what happened.

---

<div align="center">

Made by **Coder Shiyar**

</div>
