# NeuroGrip-50 — Simulated EEG Prosthetic-Arm Prototype

**Project type:** Software prototype / academic project  
**Live demo:** [Open NeuroGrip-50](https://tranquil-chimera-3d5285.netlify.app/)  
**Current signal scope:** Simulated EEG-like input; no physical EEG headset integration is claimed.

## Overview
NeuroGrip-50 explores how brain-signal-inspired input could be translated into commands for a virtual prosthetic arm. The project aims to make assistive-technology concepts easier to demonstrate through an accessible software prototype.

The current demo is a simulation, not a clinically validated brain-computer interface. It should not be represented as reading a person's actual brain activity or controlling a real prosthesis.

## Project goals
- Explore an EEG-inspired interaction workflow.
- Visualize a virtual prosthetic arm and gesture-driven actions.
- Develop a target library of up to 50 gesture concepts.
- Explore webcam-based and voice-based interaction as complementary control methods.
- Demonstrate task scenarios in a software environment.

The 50-gesture count, webcam workflows, voice workflows, and individual task scenarios are project goals until each is verified in the current live build and source code.

## Related code repositories
- [NeuroControl](https://github.com/shravyab06-27/NeuroControl) — React / TypeScript web dashboard prototype with simulated EEG workflows, gesture controls, visualizations, and session-oriented UI.
- [NeuroArm](https://github.com/shravyab06-27/NeuroArm) — React Native / Expo mobile prototype with simulated signal flow, gesture controls, and prosthetic-arm animation.

These are related prototypes. They should not be treated as proof of physical EEG acquisition, validated machine-learning accuracy, or hardware control.

## Development and verification
The live demo URL was supplied by the project owner. The full source and build configuration for that exact deployment have not yet been independently matched to the related repositories.

Before claiming a feature as implemented, verify it in the deployed application and corresponding source. Useful evidence to add:
1. Screenshots of the main dashboard and arm visualization.
2. A short demo showing the simulated input-to-gesture workflow.
3. A verified list of gesture names and mappings.
4. Webcam and voice interaction tests, if included in the build.
5. Reproducible setup instructions and automated test/build results.

## Limitations and responsible-use note
- Current project scope is software simulation; no physical EEG hardware integration is established.
- No clinical validation or medical-device certification is claimed.
- No real prosthetic hardware or motor-control deployment is claimed.
- Do not use the prototype for medical decisions or connect it to a real assistive device without appropriate engineering, safety testing, and expert review.
