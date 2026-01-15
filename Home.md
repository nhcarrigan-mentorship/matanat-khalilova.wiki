## Project Overview
An AI-powered communication tool that "translates" dysarthric or difficult-to-understand speech into clear, humanoid audio in real-time. It allows users with speech impairments to participate in digital spaces like Zoom meetings or voice-activated tech.

## Problem Statement
People with speech disabilities (e.g., from Stroke, CP, or ALS) are often misunderstood by humans and ignored by standard AI voice assistants. This tool gives them their "digital voice" back.

## Core Features (MVP)
1. Personalized Voice Training: A module where the user records specific phrases to help the AI learn their unique speech patterns.
2. Speech-to-Clean-Text: High-accuracy transcription that understands the user’s specific phonetic nuances.
3. Text-to-Speech (TTS) Output: Converting the cleaned text into a natural-sounding voice.

## Nice-to-Have Features
1. Video Call Integration: A virtual microphone driver so the "clean" voice can be used directly in Zoom/Teams.
2. Common Phrases Library: Quick-access buttons for frequently used sentences to reduce fatigue.

## Stretch Goals
1. Emotion Mapping: Analyzing the user's tone to ensure the "translated" voice sounds happy, serious, or urgent based on the original input.
2. Mobile Companion App: A portable version for face-to-face grocery shopping or appointments.

## Technical Stack
- Front-end: React (Web) or React Native (Mobile)
- Back-end: Python (FastAPI or Flask) — Python is essential for AI libraries.
- Database: PostgreSQL (to store user profiles and training metadata)
- Other: OpenAI Whisper API (for transcription), ElevenLabs API (for high-quality TTS), PyAudio for sound processing.

## Project Structure
- Audio Engine: Handles microphone input and noise reduction.
- Training Module: Manages the dataset of the user's "difficult speech" vs. "intended text."
- Inference Pipeline: The sequence of capturing audio -> AI processing -> Audio output.

## Success Criteria
- [ ] User can speak a sentence that is 50% "unclear" and get 95% accurate text output.
- [ ] The total time from "Speech Start" to "Clean Audio Output" is under 3 seconds.
- [ ] User can successfully save and retrain their voice profile.
