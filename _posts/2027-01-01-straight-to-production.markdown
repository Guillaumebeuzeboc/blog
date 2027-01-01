---
layout: post
title: "Straight to production: How I’m replacing my Android apps with vibe coding"
date: 2027-01-01 00:00:00 +0000
categories: [ai, web, android]
---

Some of the simplest apps on my phone show ads or ask me to pay for “Pro” features. A guitar tuner, for example. Why should I watch a 5 seconds ad every time I want to tune my guitar when I can vibe-code one in a few seconds?

A 20 seconds voice message to my Hermes agent and there it was. I just downloaded the file, opened it with my browser, approved the permission to the mic and the app was just perfectly working.
Then I needed a way to get updates and maybe other apps. So I needed a way to distribute my web apps for my phone.

## Production is my phone

These are small web apps. The tuner uses the phone's microphone, the compass and level use its IMU, and none of those needs a backend. Then I realized I essentially need to do the same thing I did for [distributing my scripts and running them from anywhere]({% post_url 2026-07-02-sh-beuzeboc-github-pages %}). I put the files in the `docs/` directory of my [ai-web-apps repository](https://github.com/Guillaumebeuzeboc/ai-web-apps/) and use GitHub Pages to serve them at [phone.beuzeboc.com](https://phone.beuzeboc.com/).

My self-hosted Hermes agent remembers how I want this done. So when I ask for a new app, it knows which repo to use and that it should push straight to `main`. GitHub Pages takes care of distributing the files. About a minute after sending a prompt, I can open the app on my phone.

I use Chrome's install feature on Android to add the apps to my phone. A service worker caches the files, so I can use the apps offline if needed.

## Let there be light (and ROS topics)

I showed this little project to my colleagues. While we were talking about what possibilities it creates, I said I could even make a flashlight if I wanted. A minute later the app was live, and one of my colleagues could open it and turn on their phone's flashlight.

Then someone else asked if I could do anything for robotics. A few prompts later I had a [live ROS 2 topic viewer](https://phone.beuzeboc.com/ros-topics/) deployed. It's basically `ros2 topic list` and `ros2 topic echo /test` in my browser. I can see the available topics, pick one, and watch its message values update.

A funny thing is that I doesn't matter if my apps don't work on someone else's phone. These apps are custom for me and I don't need to support iOS or ten different versions of Android. I made it for myself and It just needs to work on my phone. Custom apps even for non-developers is most probably the future.

## About the future of applications deployment

Once the path from a prompt to a URL was set up, making another small app took very little effort.
Anyone can vibecode such small apps and in the future even more complicated apps with backend etcetera will be vibecodable by anyone.

At some point it might make sense to have reusable pieces for identity, security, databases, user management, etc.

Some people spent so much time and money optimizing database and depoyment for millions of users, but who needs a performant database when your gardening app will literally be used by only your partner and you  and handle 2 changes a day?
