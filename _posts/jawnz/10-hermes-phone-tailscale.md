---
title: Hermes on my phone, from anywhere
id: hermes-phone-tailscale
category: software
tag: Hermes agent · Tailscale · phone
date: 2026-11
order: 10
accent: sky
layout: side-by-side
image: photos/hermes-logo.png
image_alt: Hermes Agent app icon
specs:
  Phone app: Hermes Mobile
  Runs on: my MacBook, at home
  Connection: Tailscale - a private network between my own devices
  Open to the internet: 'no'
  Status: works, when I remember to start it
---

Hermes has a phone app now. I got on the beta back in November, and as of December 16 anyone can download it. You can pay for a hosted version, but I already run Hermes on my own computer, so I pointed the phone at that. Mine is at home. So the question was how to reach my laptop from anywhere without opening a door to the whole internet.

The answer was Tailscale. It puts your own devices on a private network together, so my phone can see my laptop from anywhere and nobody else can. The agent's dashboard only listens on that private address, and it's behind a password. If you're not one of my devices, there's nothing there to find.

It worked the first night. From the phone I can see my agents and all my regular chats, same as on the laptop.

The limits: it only works while my laptop is awake and the window running the server stays open. Debating whether to switch it over to the 3090s.
