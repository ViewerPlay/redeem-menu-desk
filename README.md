# Redeem Menu desk app

The free Windows desk app for **Redeem Menu**, a Twitch extension by [ViewerPlay](https://viewerplay.com/): viewers
spend Bits on your sounds, pictures, clips and scene changes, and this app plays them on your stream through OBS or
vMix.

**[Download the latest version](https://github.com/ViewerPlay/redeem-menu-desk/releases/latest/download/Redeem-Menu-Setup.exe)**
Â· [Setup guide](https://viewerplay.com/redeem-menu/) Â· [Privacy](https://viewerplay.com/redeem-menu/privacy/)
Â· [Terms](https://viewerplay.com/redeem-menu/terms/) Â· Support: support@viewerplay.com

## Is it safe?

A fair question about anything you install on your streaming PC. Here's what the desk app can and can't do.

- **It can't take over your Twitch account.** *Sign in with Twitch* asks Twitch for no permissions, and Twitch's own
  screen shows that when you approve it. The desk app can't read your chat or whispers, change your channel or
  stream as you. Channel Points, if you turn them on, have their own sign-in that asks for one permission: managing
  your channel's Channel Points rewards.
- **It never asks for your Twitch password, your stream key or any payment details.** Viewers pay in Bits, in
  Twitch's own Bits box, and Twitch pays you.
- **It installs without admin rights, in your Windows account only:** its program folder
  (`%LOCALAPPDATA%\Programs\Redeem Menu`), shortcuts on the Start menu and desktop, a Startup shortcut so it starts
  with Windows (switch that off in Task Manager â†’ Startup apps), and an entry in Settings â†’ Apps to uninstall it.
- **Only your PC can reach it.** The desk app and the overlay answer on this PC only, unless you tick *Show the
  overlay on another computer on my network* in Setup; that address carries a key.
- **Your media stays on your PC.** The only pictures it uploads are small ones (192 pixels) of the pictures and
  clips you choose to show on the menu, and you can turn each off. Your OBS password never leaves your PC.
- **It only connects to** Twitch, Redeem Menu's own server (which passes paid redeems to your PC), GitHub (to check
  for updates), Google Fonts (for the lettering on its pages) and, only if you link them, ViewerPlay's other tools.

## Check your download

Each release lists its file's fingerprint (SHA-256). To check the file you downloaded, run this in PowerShell and
compare the Hash it shows with the one on the release:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Redeem-Menu-Setup.exe"
```

Windows may say "Windows protected your PC" because the installer isn't code-signed yet. Click **More info**, then
**Run anyway**.
