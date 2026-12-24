---
slug: nfc-sticker-smart-home
title: Controlling my house with a $0.20 NFC sticker
authors: [byjg]
date: 2026-12-23
tags: [home-automation, nfc, tuya, python, simplicity]
description: How a cheap NFC sticker and a small Python server let anyone in my house control the smart plugs, without installing an app.
image: ./cover.jpg
---

# Controlling my house with a $0.20 NFC sticker

![WIFI ZONE plaque with a QR code for the visitor network and an NFC sticker behind it](./cover.jpg)

I have several smart power switches at home. Each one is from a different brand, and each brand has its own app. After some time, I gave up on the smart part and just used the button on the switch to turn it on and off.

Recently I found cheap NFC stickers. The first thing I did was a WIFI ZONE plaque: a QR code for the visitor network, and behind it an NFC sticker with the same information. Then I started to think more about it.

One thing I did not like was the garage light. It is on a smart power switch, and to turn it on I had to open my cellphone, find the app and tap the button. I could do it manually, but I had to cross the garage first. So, why not use an NFC sticker to turn on the lights?

{/* truncate */}

I wanted something simple. Something that did not need anything installed on my cellphone, and voila, I could control a device.

The first question was how I could control the smart switches I already had. I could buy another smart device to control them, or put them on Alexa, Google or Home Assistant. But I wanted something simple and cheap, with no big infrastructure, and my commands stay on my local network.

So I started looking at the smart plugs and how they work. PrimeWire, Treatlife, different brands and different apps. But under the hood, most of these generic devices use the same platform: Tuya. The brand app is basically the Tuya app with another logo.

Tuya not only let me control all these devices through a single API, it also let me build my own API on top of it, where I could program my own controls.

Now I had a single API to control everything. The next question was how to make it actionable. I also had another requirement: anyone in my house should be able to use it, without installing an app.

The simplest answer was a URL. Every phone knows how to open a link. But I did not want anyone typing a URL. So, why not use the $0.20 NFC stickers I bought and write the URL on them?

Behind the URL is a single small Python server. It receives the URL and sends the command to the device. It runs at home, talks to the devices on my local network, and only answers to a valid token.

I wrote the toggle URL on the sticker. I tap my phone on it, the browser opens the link, and the device turns on or off. I tested it on Android.

![NFC sticker on the garage door frame, and the smart plug it controls](./garage.jpg)

Then I connected the garage light, lamps and the wall air conditioner. The air conditioner is old and its controls are analog. When the power comes back, it continues with the last settings, because the knobs are physical. The plug I used for it is rated for 1800W.

The sticker has an adhesive, so I can put it anywhere: next to the bed, on the door, on the wall.

In the end, I have a sticker that costs $0.20 and a small server at home, and anyone in my house can use it.
