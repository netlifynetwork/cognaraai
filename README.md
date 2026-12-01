# Cognara AI

A Windows-friendly, browser-based Cognara AI preview.

## Run on Windows
1. Download the repository ZIP from GitHub or clone it.
2. Extract the ZIP.
3. Open index.html in Chrome or Microsoft Edge.
4. Internet access is required for Gemini chat.

## Included
- Chat interface with Orion 1.1, Flash 1.1 and Reason 1.1 profiles
- Projects workspace
- Artifacts starter workspace for Docs, Slides and Design
- Code scratchpad with copy and download
- Plugins directory preview
- Models and pricing pages
- No login or signup yet, as requested

## Backend
Supabase project: lmxogpgkeivobepnojql
Edge Function: chat
Required Supabase Edge Function secret: GEMINI_API_KEY

Cognara model profiles currently map to Gemini API models:
- Orion -> gemini-2.5-flash
- Flash -> gemini-2.5-flash-lite
- Reason -> gemini-2.5-pro

Orion, Flash and Reason are Cognara product profiles powered by Gemini, not independently trained foundation models.

## Deploy to Netlify
Connect this repository to Netlify, set the publish directory to `.`, and leave the build command empty.