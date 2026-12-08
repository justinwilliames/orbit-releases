# Orbit releases

Public download and update feed for the Orbit Mac app. This repository holds release
files only. The source lives in a private repository.

- Download: the newest release on the [Releases page](https://github.com/justinwilliames/orbit-releases/releases/latest).
- Update feed (Sparkle): `https://github.com/justinwilliames/orbit-releases/releases/latest/download/appcast.xml`

Every update is signed with Orbit's Sparkle EdDSA key. The app checks that signature
before it installs anything, so a file here that was not signed with that key is refused.
