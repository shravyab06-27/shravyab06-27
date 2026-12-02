# NeuroGrip-50 — Simulated EEG Prosthetic-Arm Prototype

<p align="left">
  <img src="https://img.shields.io/badge/Project-Portfolio%20Case%20Study-2563EB?style=flat-square" alt="Portfolio case study" />
  <img src="https://img.shields.io/badge/Documentation-Available-2EA44F?style=flat-square" alt="Documentation available" />
</p>


**Project type:** Software prototype / academic project  
**Live demo:** [Open NeuroGrip-50](https://tranquil-chimera-3d5285.netlify.app/)  
**Current signal scope:** Simulated EEG-like input; no physical EEG headset integration is claimed.

## Project snapshot

| Item | Details |
|---|---|
| Problem area | Accessible assistive-technology prototyping |
| Approach | Translate simulated EEG-like commands into virtual arm interactions |
| Current input | Simulated signals; no physical EEG headset |
| Demo | [Open live prototype](https://tranquil-chimera-3d5285.netlify.app/) |
| Source | [NeuroControl](https://github.com/shravyab06-27/NeuroControl) · [NeuroArm](https://github.com/shravyab06-27/NeuroArm) (private) |

## Overview

NeuroGrip-50 explores how brain-signal-inspired input could be translated into commands for a virtual prosthetic arm. The project aims to make assistive-technology concepts easier to demonstrate through an accessible software prototype.

The current demo is a simulation, not a clinically validated brain-computer interface. It should not be represented as reading a person's actual brain activity or controlling a real prosthesis.

## Related source code

The project has two related code repositories:

- [NeuroControl — Web dashboard](https://github.com/shravyab06-27/NeuroControl) — React, TypeScript, and Vite application with EEG simulation, gesture controls, visualizations, session-oriented UI, and PWA setup.
- [NeuroArm — Mobile prototype](https://github.com/shravyab06-27/NeuroArm) — React Native / Expo application with simulated signal flow, gesture controls, and an animated prosthetic-arm view.

**Repository access note:** Both source repositories are currently private. The links are included for project traceability; public portfolio visitors will need access until the repositories are deliberately made public. The related repositories have not been confirmed as exact source exports of the deployed Netlify site.

## Verified technology from the related source repositories

**Web dashboard (NeuroControl)**
- React + TypeScript + Vite
- Tailwind CSS and shadcn/ui
- Supabase client integration
- Recharts and React Router

**Mobile prototype (NeuroArm)**
- React Native
- Expo SDK 53 / Expo Router
- TypeScript
- React Native SVG and Reanimated
- Supabase client dependency

A dependency being present does not by itself prove a live backend is configured. Verify environment variables, authentication, and database connectivity before describing those integrations as production-ready.

## Run locally

For the web dashboard:
```bash
npm install
npm run dev
```

For the mobile prototype:
```bash
npm install
npx expo start
```

Use the relevant repository's `package.json` for exact scripts and configure environment variables locally. Never commit API keys, service-role credentials, or personal health data.

## Project goals

- Explore an EEG-inspired interaction workflow.
- Visualize a virtual prosthetic arm and gesture-driven actions.
- Develop a target library of up to 50 gesture concepts.
- Explore webcam-based and voice-based interaction as complementary control methods.
- Demonstrate task scenarios in a software environment.

The 50-gesture count, webcam workflows, voice workflows, and individual task scenarios are project goals until each is verified in the current live build and source code.

## Evidence still to add

The public documentation repository does not currently contain verified screenshots of the running application. Add:
1. Screenshots captured from the actual dashboard and mobile app.
2. A short demo showing the simulated input-to-gesture workflow.
3. A verified list of gesture names and mappings.
4. Webcam and voice interaction tests, if included in the build.
5. Reproducible setup instructions and automated test/build results.

## Limitations and responsible-use note

- Current project scope is software simulation; no physical EEG hardware integration is established.
- No clinical validation or medical-device certification is claimed.
- No real prosthetic hardware or motor-control deployment is claimed.
- Do not use the prototype for medical decisions or connect it to a real assistive device without appropriate engineering, safety testing, and expert review.
