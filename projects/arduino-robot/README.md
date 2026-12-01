# AI Talking Robot — Arduino + Python

**Project type:** Tutorial-guided robotics implementation  
**Status:** Completed project (as reported by the developer); source files and a runnable build are not yet included in this documentation repository.

## Overview

This project is an Arduino-based talking robot developed by following the tutorial **[Learn to Build your First AI Robot in 1 Hour | Python Programming](https://youtu.be/x0oUZ4HS7lg?si=Pil_CsW5gRa2hHdz)**. The tutorial demonstrates a robot that combines speech interaction with servo-driven physical gestures.

This entry credits the tutorial as the source for the development approach. It does not claim the tutorial's code or design as wholly original work. Any changes made independently should be documented separately.

## Technologies and concepts shown in the reference

- **Python** for application logic and speech/AI interaction.
- **Arduino Uno** and Arduino IDE for hardware control.
- **Servo motors** for head and arm movement.
- **Serial communication** between Python and Arduino.
- **CVZone** and the Arduino Servo library for the tutorial's control workflow.
- **Speech recognition, an AI language-model API, and text-to-speech** for conversational interaction.

The tutorial also demonstrates a cardboard robot body and servo-based gestures. These are reference implementation details; the exact components and features in the developer's own build should be confirmed against the original source and project photos before making more specific claims.

## Reference and attribution

- Tutorial: [Learn to Build your First AI Robot in 1 Hour | Python Programming](https://youtu.be/x0oUZ4HS7lg?si=Pil_CsW5gRa2hHdz)
- The video description provides a course-files link: [Computer Vision Zone — Build Your AI Robot Basic](https://www.computervision.zone/courses/build-your-ai-robot-basic/).

## Reproducibility checklist

To make this project independently reviewable, add:
1. Python source files and dependency list (remove API keys and secrets).
2. Arduino sketch and pin/wiring diagram.
3. Hardware component list and power-supply details.
4. Photos or a short video of the actual robot.
5. Setup instructions, including the Python version and required Arduino libraries.
6. A short note listing any modifications made beyond the tutorial.

**Security note:** Never commit Gemini/OpenAI/API credentials, Wi-Fi passwords, or other secrets. Use environment variables or a local untracked configuration file.

