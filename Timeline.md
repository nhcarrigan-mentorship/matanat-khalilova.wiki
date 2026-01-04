**Goal:** A web app where you record audio, it processes via API, and plays back clear text/audio.

**Timeline**

* **Month 1:** The Core AI Engine

1. Week 1: Set up a React frontend with a "Record" button. Get microphone access working.

1. Week 2: Set up a Python (FastAPI) backend. Connect it to the OpenAI Whisper API.

1. Week 3: Send the recorded audio from the Frontend -> Backend -> OpenAI -> Back to Frontend.

1. Week 4: Display the "translated" text on the screen.
***

* **Month 2:** Personalization & Auth

1. Week 5: Add Clerk or Firebase for User Login.

1. Week 6: Create a "Training" page. Allow users to save their specific "unclear" recordings to their profile.

1. Week 7: Implement Prompt Engineering. When sending audio to the AI, include a "hint" based on the user's profile (e.g., "The user has a slur on 'S' sounds").

1. Week 8: Add Text-to-Speech (TTS) so the app "speaks" the cleaned text aloud.
***

* **Month 3:** Refinement & Polish

1. Week 9: Optimize latency. Make the "Thinking..." state look professional.

1. Week 10: Add a "History" tab so users can see past translations.

1. Week 11: Final UI/UX polish (Tailwind CSS). Make it accessible (high contrast, big buttons).

1. Week 12: Deployment (Vercel/Render) and record a demo video for my portfolio. 