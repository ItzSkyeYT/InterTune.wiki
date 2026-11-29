<!-- wiki title: Updates -->
# Updates

InterTune is not on the Play Store, so its updates come from GitHub, or from F-Droid if that is where you installed it. The app can check for a new version, download it and hand it to Android to install. Android always asks you to confirm, and only installs an update signed like the app you already have.

Checking is off until you turn it on.

## Turning it on

First time setup asks "Hear about new versions?". Whatever you answer is remembered.

You can change your mind at any time in Settings > Updates, with the switch called "Tell me about updates". On screen it says: "Checks GitHub and intertune.app for a new version each time you open the app. Nothing installs without your OK."

## What it checks

It looks at InterTune's own releases at [github.com/ItzSkyeYT/InterTune](https://github.com/ItzSkyeYT/InterTune), not at [OuterTune](https://github.com/OuterTune/OuterTune), the project InterTune was forked from. Drafts and test builds marked as pre-releases are never offered.

Since 0.13 it also asks intertune.app, which has the newest version's details in a signed file, so you still hear about an update when GitHub can't be reached. If the two differ, the newer version counts.

It checks when you open the app. **Check in the background** can also look while the app is closed: "Only when the app opens" (the default), "Every hour", every 2, 5 or 10 hours, or "Once a day". You are told once when there is something new.

If a check fails, because you are offline or neither of them can be reached, the app says nothing and tries again next time.

## Why it asks first

A check is a request to GitHub's servers and, since 0.13, one to intertune.app too. They can see your IP address and roughly when you opened your music player. That is not a lot, but a music player does not need it to play music, so it is your call.

## When there is a new version

Settings > Updates shows a section called "Available", and the Settings list says "Version 0.13 is available", or whatever the new version is. The app can also show a window, "InterTune 0.13 is available", with **Install** and **Remind me later**.

- **Download and install** downloads the new version and asks Android to install it. The first time, Android asks you to allow InterTune to install apps. It never installs anything without you confirming.
- While Android installs it, a screen called "Installing InterTune 0.13" says what is happening. When it is done, InterTune closes by itself and the music stops. Open it again to use the new version.
- **Open the release page instead** opens the release on GitHub, to read what changed or download the file yourself. Useful if the in-app install does not work on your phone.
- **Skip this version** stops the app offering that version by itself, when you open it and in the background. **Check for updates** still offers it when you ask by hand. A later version is offered as usual.

**Download updates automatically** fetches the new version in the background, so it is ready the moment you want it. Android still asks you to confirm the install.

### On a Samsung phone

Samsung's Auto Blocker can stop the install. If it does not go through, the app says so and offers **Open Auto Blocker**: turn it off, come back to InterTune, and the install starts again by itself. Once the new version is in, it reminds you to turn Auto Blocker back on. This works for updates from 0.12.6 on.

### Installed from F-Droid

Settings > Updates says "Updates come from F-Droid", and the button reads **Update in F-Droid**. F-Droid builds each release itself, so a new version can take a little while to appear there after it is on GitHub.

## Checking by hand

Settings > Updates has a row called "Check for updates". It checks straight away, even with the switch off. While it works you see "Checking for updates". If there is nothing new you see "No updates available", and if neither GitHub nor intertune.app could be reached, "Could not check for updates".

## Which version am I running?

Settings > Updates, at the bottom, under the heading "Application information". The row called "Installed version" shows the version name with a number in brackets after it, like 0.13 (104). The number in brackets is the build number, the one the update check compares. Quote both when you report a problem at [github.com/ItzSkyeYT/InterTune/issues](https://github.com/ItzSkyeYT/InterTune/issues).
