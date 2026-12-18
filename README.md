<p align="center">
  <img src="BathHack2026/Assets.xcassets/AppIcon.appiconset/FindMyToiletIcon-iOS-Default-1024x1024@1x.png" alt="FindMyToilet app icon" width="120" />
</p>

<h1 align="center">FindMyToilet</h1>

<p align="center">
  <em>Nature doesn't wait — and neither should you.</em>
</p>

<p align="center">
  A crowd-sourced iOS app for finding, rating and reviewing public toilets nearby.<br/>
  Built in 24 hours at <strong>Bath Hack 2026</strong>.
</p>

<p align="center">
  <img alt="Swift" src="https://img.shields.io/badge/Swift-SwiftUI-F05138?logo=swift&logoColor=white" />
  <img alt="iOS" src="https://img.shields.io/badge/iOS-26-000000?logo=apple&logoColor=white" />
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white" />
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white" />
  <img alt="Hackathon" src="https://img.shields.io/badge/Bath_Hack-2026-blueviolet" />
</p>

---

## About

FindMyToilet is an iOS app for finding public toilets near you. Users add toilets to a shared map, say whether they're free, and leave ratings and reviews with photos. It has an iOS frontend built in SwiftUI and a Node.js backend.

## Screenshots

<p align="center">
  <img src="docs/screenshots/welcome.jpg" alt="Welcome screen" width="250" />
  &nbsp;
  <img src="docs/screenshots/list.jpg" alt="Nearby toilets list" width="250" />
  &nbsp;
  <img src="docs/screenshots/detail.jpg" alt="Toilet details and reviews" width="250" />
</p>

## Features

- **Map and list view.** See every toilet near you, with its rating, photo and distance.
- **Code Brown.** One tap picks the best nearby toilet based on rating and distance.
- **Add toilets.** Give it a name, description, location, photo and whether it's free or paid.
- **Reviews.** Leave a star rating, write-up and photo.
- **Accounts.** Sign up and sign in with sessions that stay logged in.

## Tech stack

- **App:** Swift, SwiftUI, MapKit
- **Backend:** Node.js, Express, SQLite, JWT auth

## Running it

```bash
cd server
npm install
npm start
```

Then set `apiUrl` in `BathHack2026/App/Constants.swift` to your server and run the project in Xcode 26.

## Team

- **Oscar Leigh** (frontend)
- **Samuel Ngo** (backend)
- **Matt Dustin Cruz** (frontend and backend)
