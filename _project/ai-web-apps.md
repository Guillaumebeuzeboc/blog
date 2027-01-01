---
layout: project_single
title: "AI Web Apps — Vibe coding straight to production"
slug: "ai-web-apps"
---

[AI Web Apps](https://phone.beuzeboc.com/) is my collection of small, single-purpose web apps for Android phones. A bunch of vibecoded stuff, built with my self-hosted Hermes Agent and pushed straight to "production" on GitHub Pages.

## From an idea to my phone

The workflow is simple: I ask Hermes to build a tool, it writes the app and pushes it to `main`, and GitHub Actions deploys the `docs/` directory to [phone.beuzeboc.com](https://phone.beuzeboc.com/). That's the path from an idea to something I can open on my phone.

Each app lives in its own directory with an `index.html` entry point. The installable apps also include a web app manifest, icons, and a service worker. GitHub Pages serves the files, keeping deployment as simple as a push.

## The tools so far

- [Guitar Tuner](https://phone.beuzeboc.com/guitar-tuner/) — a chromatic tuner using the microphone and autocorrelation pitch detection. Installable and works offline.
- [Compass](https://phone.beuzeboc.com/compass/) — a magnetic compass using the phone's orientation sensors. Installable and works offline.
- [Bubble Level](https://phone.beuzeboc.com/level/) — a bullseye level using the phone's orientation sensors. Installable and works offline.
- [Flashlight](https://phone.beuzeboc.com/flashlight/) — a camera-flash torch using the browser's camera API. Installable, with torch support depending on the device and browser.
- [ROS Topics](https://phone.beuzeboc.com/ros-topics/) — a little robotics tool to list ROS 2 topics and live-echo their messages as JSON through a robot's `rosbridge_server` WebSocket connection.

It's a playground for turning small ideas into tools I can actually use, with a very short loop between asking for a change and trying it on my phone.

[Try the apps](https://phone.beuzeboc.com/)

[View the source on GitHub](https://github.com/Guillaumebeuzeboc/ai-web-apps/)
