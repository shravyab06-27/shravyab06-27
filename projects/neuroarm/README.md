# NeuroGrip-50 — Mobile Companion Prototype

<p><img src="https://img.shields.io/badge/Project-Portfolio%20Case%20Study-2563EB?style=flat-square" alt="Portfolio case study" /></p>

## Overview
A React Native and Expo mobile prototype related to NeuroGrip-50. It demonstrates how simulated EEG-like signals can be mapped to gesture controls and a virtual prosthetic-arm view.

## Features found in the source
- Simulated EEG stream and signal-quality calculation
- Alpha, beta, and theta wave visualization
- Gesture controls for rest, open, close, and rotation
- Animated prosthetic-arm illustration
- AI-insights panel and session-history integration

## Technology
React Native 0.79 · Expo SDK 53 · Expo Router · TypeScript · React Native SVG · Reanimated

## Run locally
```bash
npm install
npx expo start
```

Use Expo Go or an appropriate emulator. Available scripts are listed in `package.json`.

## Source
[NeuroArm repository](https://github.com/shravyab06-27/NeuroArm) *(currently private)*

## Limitations
The current documented workflow uses simulated signals and does not acquire real EEG from a headset. It is not a medical device or validated brain-computer interface. Do not connect it to a real prosthesis or use it for medical decisions.
