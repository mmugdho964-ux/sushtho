# Sushtho (সুস্থ)

**Speak your symptoms. See a doctor. Find the medicine.**

A Bangla voice-first AI app that connects people outside Dhaka to specialist doctors and to nearby pharmacies that have their medicine in stock.

Aethermind (BRAC University Computer Club) · Round 1 · Track: Medical and Healthcare

## Links

* Live mockup: https://mmugdho964-ux.github.io/sushtho/
* Pitch deck (PDF): https://drive.google.com/file/d/1BrbozySZs-FLin7uzTeMPML8EjRIx-6S/view?usp=sharing
* Video pitch: https://youtu.be/ewnxogOmDLw?si=5b39b3ZHrS9N6Vba

## Problem

* Specialist doctors are concentrated in Dhaka, so people in villages and small towns travel far for tests and treatment.
* Local pharmacies are not connected and do not show what they have in stock, so finding an emergency medicine means going from shop to shop.

## Solution

1. **Speak or type in Bangla.** Safety rules catch red-flag symptoms first (and trigger a 999 alert), then an AI model rates urgency (low, medium, emergency) and suggests the right specialist.
2. **Book a remote specialist** and join a video call, with an audio-only option for weak networks.
3. **Scan the prescription.** The app reads each medicine (the user can correct any name) and shows the nearest pharmacies that have all of them in stock, or the same medicine under another brand.
4. **Emergency requests** for blood or medicine go to nearby pharmacies and donors.

The app gives guidance, not a diagnosis. Registered doctors make every medical decision.

## What this repository contains (Round 1)

* `index.html`: a **static frontend mockup** of the core user flow. It uses sample data only. It has no backend, no database and no AI code.
* `README.md`: this documentation.

**Try the flow** (Bangla by default, use the button to switch to English):

1. Tap the mic or an example, then **Check urgency**. The app asks two short questions out loud and you answer with the mic. Each example gives a different result: low, medium or emergency (with a 999 button). Results are read aloud, and the Voice button turns this off.
2. For the child example, open **See pediatricians**, pick a slot and book.
3. Open **Medicine**, say the medicine names or take the sample prescription photo, correct a name if you like, and view pharmacies with stock, with Call and Directions buttons.
4. Open **Emergency** to post a blood or medicine request.

The demo is set in **Sherpur** to show the real user: someone outside Dhaka reaching doctors in Dhaka and Mymensingh.

## Planned architecture (documentation only)

|Layer|Plan|
|-|-|
|App|Bangla mobile web app (PWA), low-bandwidth, voice and text input|
|Backend|Python FastAPI service, one Postgres database (doctors, pharmacies, stock, requests)|
|AI|Red-flag rules first, then an LLM for triage; Whisper for Bangla speech-to-text; a vision model for printed prescriptions with manual correction|
|Services|Jitsi video calls, OpenStreetMap pharmacy map|

Backend, database and AI code will be added only after the Round 1 code freeze ends (December 11, 12:00 PM).

## Risks and how we handle them

|Risk|Our answer|
|-|-|
|Wrong AI advice|Rules override the AI for red flags. Output is guidance only, always with a 999 reminder.|
|Pharmacy stock goes stale|Simple tick-list updates, free for 3 months, a "last updated" time on every shop.|
|Weak rural internet|Text fallback for voice, audio-only calls, small pages.|
|Handwritten prescriptions|Start with printed prescriptions and let the user correct names.|
|Doctor supply and trust|Only registered doctors; start with a small group and a partner NGO.|

## UN SDG alignment

**SDG 3, Target 3.8** (universal health coverage, including access to essential health services and medicines). Official indicator: 3.8.1, coverage of essential health services.
Pilot metrics (first 3 months, one upazila): 500 consultations delivered outside Dhaka, medicine found in under 10 minutes, 80% of emergency requests answered within 30 minutes. Targets are assumptions to be validated.

## Team

Team Sushtho · Yea Noor Tazrin · Mahmud Ahmed Mugdho



