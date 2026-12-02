# EduHealth — Healthcare, Education & Accessibility Platform

<p align="left">
  <img src="https://img.shields.io/badge/Project-Portfolio%20Case%20Study-2563EB?style=flat-square" alt="Portfolio case study" />
  <img src="https://img.shields.io/badge/Documentation-Available-2EA44F?style=flat-square" alt="Documentation available" />
</p>


**Status:** Project reported completed by the developer; source code is available in the private application repository.  
**Development approach:** AI-assisted development using OnSpace AI.

## Project snapshot

| Item | Details |
|---|---|
| Problem area | Bringing healthcare information and learning resources together |
| Approach | Single web-platform concept with informational pages |
| Development | AI-assisted with OnSpace AI |
| Frontend | React 18 · TypeScript · Vite · Tailwind CSS |
| Source | [EduHealth application repository](https://github.com/shravyab06-27/app-7ud51k37o4jl) (private) |

## Overview

EduHealth is a single web platform concept bringing healthcare information, educational resources, and accessibility-focused content together. The current source presents these areas as informational pages and solution showcases.

## Features verified in the source

- Home page introducing the platform and its three focus areas.
- Solutions page with healthcare, education, and accessibility content.
- Case Studies, Services, Resources, About, and Contact pages.
- Responsive, component-based interface using React and Tailwind CSS.
- Contact form with client-side input validation and a local success toast.

**Important implementation note:** The current Contact form handler logs submitted data to the browser console and displays a toast; it does not send the message to a backend or email service. Contact details shown in the UI should be replaced with verified project-owner contact information before public deployment.

## Technology verified in the source repository

- React 18
- TypeScript
- Vite
- Tailwind CSS
- React Router
- Supabase JavaScript client dependency

A Supabase client dependency is present, but the inspected application routes and pages do not establish a configured live database or authentication workflow. Do not claim working login/registration or production backend integration without testing the relevant implementation and configuration.

## Run locally

From the application source repository:

```bash
npm install
npm run dev
```

Check the repository's `package.json` for scripts and configure any required environment variables locally. Never commit API keys, access tokens, or real patient information.

## Source and evidence

- **Application source:** [EduHealth application repository](https://github.com/shravyab06-27/app-7ud51k37o4jl) (currently private; public visitors may not be able to access it).
- **Development platform:** [OnSpace AI](https://www.onspace.ai/).

The documentation repository does not yet contain verified screenshots of the running application. Add screenshots captured from the actual build and a public demo link after checking them.

## Scope and responsible use

The healthcare, education, and accessibility solution descriptions are informational showcase content. They should not be represented as deployed diagnostic AI, clinical services, or validated accessibility tools. This is an educational information platform, not a substitute for professional medical advice, diagnosis, or treatment.
