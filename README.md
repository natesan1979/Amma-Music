# Amma Music

[Download the latest Android APK](https://github.com/natesan1979/Amma-Music/releases/latest/download/Amma-Music.apk)

[Release notes](https://github.com/natesan1979/Amma-Music/releases/latest)

Amma Music is an Android cloud music player. This repository distributes signed APK releases and update metadata. Application source and signing keys are not published.

## Install and update

Android 8 or later is required. Install the latest APK once to enable the update channel. Keep the existing app installed: updates signed with the same key preserve Favorites and playlists. Uninstalling clears local saved data.

When opened, the app checks this repository's latest release. If a newer signed APK is available, it verifies the file and starts Android's update process. Android may ask you to allow updates from Amma Music or confirm installation. Updates are deferred while playback is active. Automatic checks can be disabled from the app's Updates menu.

The publisher must publish a newer versioned APK together with its matching update.json as a GitHub Release. Editing this README alone does not update installed apps. Devices need an internet connection and must open the app to check for updates.

## Personal playlists

Create playlists, add or remove songs, and change their order. Playlists stay on each phone and contain cloud references, not copies of audio files. Favorites remain separate. Cloud playback requires internet.

## Song requests

Open the app menu and choose Request song. Text requests do not require sign-in. The separate photo request option requires the sender's Google sign-in and accepts one image up to 10 MB. Requests are handled through Google Forms. Owner contact details are not embedded in these request links. Google displays its own account and privacy information to respondents.

Lyrics controls are shown only when supplied lyrics are available. No third-party lyrics search is performed.
