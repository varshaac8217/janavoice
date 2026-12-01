# JanaVoice – Voice-First Civic Complaint Assistant (Prototype)

Speak a civic problem in Kannada, Hindi or English. The assistant collects the location and details, reads the complaint back, and submits only after the citizen confirms. The reference number is a DEMO number, not an official one.

## Run
1. Open `index.html` in Chrome on Android (best speech support) or desktop Chrome.
2. For microphone and GPS, serve it over HTTPS or localhost:
   `python3 -m http.server 8000` then open http://localhost:8000
3. No microphone? Use the typing box. Everything works with text too.

## Features
- Voice greeting, language choice (ಕನ್ನಡ / हिन्दी / English)
- Speech-to-text and text-to-speech (browser Web Speech API)
- Category detection: road/pothole, garbage, water, street light, drain
- Follow-up questions for location and details, read-back, yes/no confirmation
- GPS location capture, photo upload (resized, with preview)
- WhatsApp sharing with a pre-written message and map link
- "My complaints" status screen (saved on the device)
- Error handling: unclear speech, missing location, blocked mic

## Pilot plan
- 100 citizens, one ward, potholes, 8 weeks
- Target: 70% complete a complaint by voice without help
- Measure: completion rate, time taken, speech accuracy, satisfaction

## Limitations
- Speech recognition depends on the browser and device.
- A web page cannot post into a WhatsApp group automatically; the citizen chooses the group in the share sheet. Automatic posting needs the WhatsApp Business API and a backend.
- Complaints are stored only on the user's device. Not connected to any government system.
