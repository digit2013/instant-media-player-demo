# Instant Media Player Demo

> A lightweight, single-tap media streaming testbed for evaluating HD playback performance across devices.

This repository contains the source and configuration for a demonstration streaming endpoint. The live instance is used to benchmark player initialization latency, adaptive bitrate behavior, and mobile-first UI responsiveness.

## 🔗 Live Demo

**Test the player live:** [https://javplaynow.com](https://javplaynow.com)

Use the demo to verify:
- Playback start time (first frame)
- Buffering frequency under variable network conditions (LTE, Wi-Fi, 5G)
- Touch/click response on iOS, Android, and desktop browsers

## 🚀 Features

- **Zero‑signup** access – no authentication required for evaluation
- **Adaptive streaming** – HD resolution adjusts to connection quality
- **Mobile‑optimized UI** – large tap targets, fullscreen support, minimal chrome
- **Low‑latency start** – pre‑fetched manifest and segment caching

## 🛠️ Local Development

This repo does **not** include the video asset storage; it references a remote streaming endpoint for demonstration.

To run a local mock version (for UI prototyping):

```bash
git clone https://github.com/YOUR_USERNAME/instant-media-player-demo
cd instant-media-player-demo
npm install  # (or simply open index.html if static)
npm start
