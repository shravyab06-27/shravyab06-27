# PharmaGuard — Pharmacogenomic Variant Analysis

**Status:** Completed prototype (as reported by the developer). A source repository has now been located.

## Overview
PharmaGuard is a web application prototype for exploring pharmacogenomic variants from VCF files and displaying drug-related interpretation results.

## Verified source repository
The application source is in [`onspace-9bfqqv-13769`](https://github.com/shravyab06-27/onspace-9bfqqv-13769). This repository is currently **private**, so the link is not publicly accessible to visitors.

The source README and package manifest identify the following implementation:
- React, TypeScript and Vite
- Tailwind CSS and component-based UI
- Supabase client and an Edge Function integration
- Browser File API for VCF file handling

The documented workflow includes VCF upload, drug selection, browser-side variant parsing, sample/demo VCF support, calling a Supabase Edge Function named `analyze-pharmaco`, and displaying returned results.

## Backend clarification
The located source documents a Supabase Edge Function workflow. A separate Python/FastAPI + `cyvcf2` backend has **not** yet been located or verified in the connected repositories. Do not describe that backend as included until its source is recovered and checked.

## Run the located frontend
From the source repository:
```bash
npm install
npm run dev
```

The application requires correctly configured Supabase environment variables and a deployed/configured Edge Function. Do not commit credentials or secret environment files.

## Scientific, privacy and safety notes
- This is an educational software prototype, not a clinical decision-support system.
- Variant interpretation and drug-related outputs require validation by qualified clinical and pharmacogenomics experts before any real-world use.
- Use synthetic or properly de-identified test VCF files only.
- A successful UI response does not establish clinical accuracy.

## Before making the source public
The located private repository currently contains a committed `.env` file. **Do not change its visibility to public until its contents have been reviewed, any credentials have been rotated if necessary, and the file has been removed from the repository history as appropriate.** Never copy secrets into this public documentation.
