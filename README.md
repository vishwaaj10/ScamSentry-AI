# ScamSentry AI

AI-powered scam awareness and message analysis using Google Gemini and Google Apps Script.

## Features
- Text analysis for suspicious SMS, WhatsApp messages, emails, job offers and investment pitches.
- Screenshot analysis for JPG, PNG and WEBP images.
- Mobile camera capture on supported browsers.
- Risk score, risk category, explanation, red flags and recommended actions.
- Browser read-aloud using speech synthesis.
- Built-in scam simulator.
- Local analysis history stored in the current browser.
- Responsive black, white, red and gold design with cursor-reactive effects.

## Technology
- Google Apps Script
- HTML, CSS and browser JavaScript
- Google Gemini API using the `generateContent` endpoint
- Browser FileReader, localStorage and SpeechSynthesis APIs

## Project files
- `Code.gs` — Apps Script backend and Gemini API calls.
- `Index.html` — user interface and browser-side interactions.

## Setup

1. Create a Gemini API key in Google AI Studio.
2. Create a new project at https://script.google.com/.
3. Paste `Code.gs` into the script editor.
4. Add an HTML file named **Index** and paste `Index.html`.
5. Open **Project Settings → Script Properties** and add:
   - Property: `GEMINI_API_KEY`
   - Value: your Gemini API key
6. In `Code.gs`, check `CONFIG.MODEL` and ensure the model is available to your API key and supports `generateContent`.
7. Deploy → New deployment → Web app. Choose execution and access settings appropriate for your use.
8. Authorize the script and open the deployed web app URL.

After changing Apps Script code, create a new version in **Manage deployments** and deploy again.

## Security and privacy
- **Never commit your Gemini API key.** Store it only in Apps Script Script Properties.
- Text and uploaded screenshots are sent to Gemini for analysis.
- Avoid uploading OTPs, passwords, PINs, full bank/card details or other sensitive information.
- Analysis history is stored in browser localStorage on the device/browser where the app is used.
- This project is an awareness aid, not a guarantee or proof that a message is fraudulent or legitimate. Verify important requests independently through official channels.

## Limitations
- Does not automatically read SMS, WhatsApp, email or call logs.
- Does not block calls, messages, websites or payments.
- Camera capture depends on browser and device; uploading an existing image is also supported.
- AI classifications can be wrong and should not be treated as definitive.

## Demo scenarios
The simulator includes bank KYC, digital arrest, fake courier, fake job offer and investment fraud examples.

## Challenge
Built for the PromptWars x Quad Bengaluru challenge: **Fraud Shield — Fighting AI-Powered Scams**.