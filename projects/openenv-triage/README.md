# OpenEnv Triage — AI Customer-Support Task Environment

<p><img src="https://img.shields.io/badge/Project-Portfolio%20Case%20Study-2563EB?style=flat-square" alt="Portfolio case study" /></p>

## Overview
An interactive front-end environment for exploring a multi-step customer-support triage workflow: classify a ticket, route it to a department, select an action, and generate a response.

## What the source contains
- Task runner for selecting and executing triage tasks
- Ticket and action panels
- Step-by-step episode logs
- Reward display and episode summary
- Documentation for observations, actions, and reward dimensions
- Three task difficulty levels referenced by the landing page

## Evaluation design
The interface describes a four-part reward model: priority classification, department routing, action selection, and response quality. Displayed baseline figures are reference values, not independently reproduced benchmark results.

## Technology
React · TypeScript · Vite · React Router · TanStack Query · Tailwind CSS · shadcn/ui

## Run locally
```bash
npm install
npm run dev
```

Use `npm run build` for a production build and `npm run lint` for the configured linter.

## Source
[OpenEnvTriage repository](https://github.com/shravyab06-27/OpenEnvTriage) *(currently private)*

## Scope and limitations
The inspected repository contains a front-end environment simulator and task-runner UI. It does not by itself establish a production customer-support service, deployed model, or independently validated benchmark performance. Use synthetic tickets in demonstrations; never include real customer personal information.
