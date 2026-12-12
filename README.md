# ULTRON JARVIS — RADHA AI (v1.0)

This is a deployable starter, not a claim that cloud AI is already connected.
It preserves the supplied RADHA portrait and the blue dashboard reference.

## What works in this build
- Responsive blue sci-fi dashboard and original RADHA portrait.
- Chat UI wired to a secure server-side Gemini API endpoint.
- Browser text-to-speech where supported.
- Optional browser speech recognition where supported.
- Local demo reply and connection check.
- API key is read only on the server (`GEMINI_API_KEY`), never in browser code.

## Important limits
- Dashboard CPU/RAM/network values are decorative, not real device telemetry.
- Browser microphone recognition varies by browser and permission; typing always works.
- This does not control the phone, open apps, read private files, or run terminal commands.
- Gemini API availability, free quota and billing depend on Google's current account/region terms. Do not assume unlimited free usage.
- Never put an API key in `public/`, `index.html`, GitHub, screenshots, or chat.

## Deploy from iPhone (GitHub + Vercel)
1. Download and unzip this project.
2. Open the existing GitHub repository: https://github.com/ramhirday237-commits/-ULTRON-JARVIS
3. Add/replace the project files in the repository root. Keep the folder layout exactly:
   - `public/index.html`
   - `public/assets/dashboard-reference.webp`
   - `public/assets/radha-portrait.jpeg`
   - `api/chat.js`
   - `package.json`, `vercel.json`, `.gitignore`
4. Commit the changes to the repository's production branch.
5. Sign in to Vercel with GitHub and import `ramhirday237-commits/-ULTRON-JARVIS`.
   - Framework preset: Other
   - Root directory: `./`
6. Create a Gemini API key in Google AI Studio: https://aistudio.google.com/app/apikey
7. In Vercel: Project → Settings → Environment Variables. Add:
   - Name: `GEMINI_API_KEY`
   - Value: your private Gemini API key
   - Environments: Production, Preview (as needed)
   Save, then redeploy the project. Never share this key with anyone.
8. Open the Vercel deployment URL and send RADHA a test message. Use “Check connection”.

## Local preview
A static preview can be opened from `public/index.html`, but the cloud endpoint will not run from a local file.
For a full local API test, use Vercel CLI on a computer:
`vercel dev`

## Troubleshooting
- `GEMINI_API_KEY ... missing`: add the key in Vercel Environment Variables and redeploy.
- `API key not valid`: regenerate the key in Google AI Studio and update Vercel.
- `quota` / `billing`: check the Google AI Studio project and current API limits.
- `404 /api/chat`: ensure the `api/chat.js` file is at the repository root, not inside `public/`.
- New code not showing: confirm the correct GitHub repo/branch is connected and redeploy.

## Final status checklist
- [ ] Files uploaded to the correct GitHub repository
- [ ] Vercel deployment succeeded
- [ ] `GEMINI_API_KEY` added privately
- [ ] Redeployed after adding key
- [ ] “Check connection” succeeds
- [ ] Chat response tested
- [ ] Microphone permission tested on supported browser
