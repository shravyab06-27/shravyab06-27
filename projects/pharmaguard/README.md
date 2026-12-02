# PharmaGuard — Pharmacogenomic Variant Analysis

<p align="left">
  <img src="https://img.shields.io/badge/Project-Portfolio%20Case%20Study-2563EB?style=flat-square" alt="Portfolio case study" />
  <img src="https://img.shields.io/badge/Documentation-Available-2EA44F?style=flat-square" alt="Documentation available" />
</p>


**Status:** Completed educational prototype (as reported by the developer). Frontend and Supabase Edge Function source have been located.

## Project snapshot

| Item | Details |
|---|---|
| Problem area | Exploring pharmacogenomic variant data |
| Input | VCF files (up to 5 MB in the inspected upload component) |
| Workflow | Parse supported gene annotations → select drug → educational summary |
| Frontend | React · TypeScript · Vite |
| Backend | Supabase Edge Function (Deno) |
| Source | [Application repository](https://github.com/shravyab06-27/onspace-9bfqqv-13769) (private) |

## Overview
PharmaGuard is a web application prototype for exploring pharmacogenomic variant annotations from VCF files and displaying an AI-generated educational summary for a selected drug.

## Verified source repository
The application source is in [`onspace-9bfqqv-13769`](https://github.com/shravyab06-27/onspace-9bfqqv-13769). This repository is currently **private**, so visitors cannot access its source.

Inspected implementation:
- React, TypeScript and Vite
- Tailwind CSS and reusable UI components
- Browser-side VCF parsing in TypeScript
- Supabase JavaScript client
- Supabase Edge Function implemented with Deno
- OnSpace AI chat-completions integration for an educational explanation

## Verified workflow
1. Upload a VCF file (the upload component accepts .vcf files up to 5 MB).
2. Parse variant records and retain records annotated for supported pharmacogenomic genes.
3. Select a drug.
4. Send the parsed annotations and drug selection to the `analyze-pharmaco` Supabase Edge Function.
5. Display and export the structured response as JSON.

The repository includes a demo VCF generator and a bundled sample VCF at `public/samples/PATIENT_001.vcf`.

## Important implementation limitations found during source review
- The VCF parser only accepts records carrying a supported `GENE` annotation in the INFO field; it is not a general-purpose VCF annotation pipeline.
- The bundled sample contains many reference-genotype (`0/0`) records, which the parser intentionally filters out. The sample should be validated with a test before being described as a robust demonstration dataset.
- The UI contains older promotional wording about risk prediction, clinical citations and CPIC-aligned dosing. The inspected Edge Function explicitly returns unknown/not-assessed risk fields and does not provide clinical recommendations, medication alternatives or dosage changes. Those UI claims should not be treated as delivered functionality.
- The AI output is an educational narrative generated from supplied annotations; the function prompt itself warns that the data may be incomplete and forbids clinical decisions.
- A separate Python/FastAPI + `cyvcf2` backend has **not** been located or verified. The inspected implementation is React/TypeScript plus a Deno/Supabase Edge Function.

## Run the frontend
From the source repository:
```bash
npm install
npm run dev
```

The frontend requires `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`, plus a deployed/configured `analyze-pharmaco` Edge Function and its server-side OnSpace AI configuration. Never commit private service-role keys or other secrets.

## Scientific, privacy and safety notes
- This is an educational software prototype, not a clinical decision-support system.
- AI-generated explanations can be incomplete or incorrect and are not validated clinical interpretations.
- Variant interpretation and drug-related outputs require review by qualified clinical and pharmacogenomics experts before any real-world use.
- Use synthetic or properly de-identified test VCF files only. Do not upload identifiable patient genomic data to an unapproved service.
- A successful UI response does not establish clinical accuracy.

## Public-release security check
The private source repository contains a committed `.env` file with frontend configuration variable names. Keep environment files out of version control; use a local `.env.example` containing placeholders instead. Before making the repository public, confirm the file contains no private credentials, review Supabase row-level security and Edge Function authorization, and remove any exposed secrets from Git history if needed. The repository has been kept private.
