# Cognara AI

Cognara AI is being developed as a Windows desktop application with Electron, not a browser-only page.

## Windows installer
The GitHub Actions workflow builds a Windows x64 installer whenever desktop app files change. Open the repository's **Actions** tab, select **Build Cognara AI Windows installer**, then download the `Cognara-AI-Windows-Installer` artifact after the run succeeds.

## Local Windows development
Install Node.js 22, open PowerShell in `desktop`, run `npm install`, then `npm start`. Build the installer with `npm run dist`.

## AI backend
Supabase project: `lmxogpgkeivobepnojql`
Edge Function: `chat`
Required secret: `GEMINI_API_KEY` (set in Supabase Dashboard → Edge Functions → Secrets).
Do not put the Gemini API key in the desktop app or GitHub.

Profiles: Orion 1.1 uses Gemini 3.8 Flash; Flash 1.1 uses Gemini 3.5 Flash-Lite; Reason 1.1 uses Gemini 3.8 Flash with reasoning-focused instructions. These are Cognara profiles powered by Gemini, not independently trained foundation models.
