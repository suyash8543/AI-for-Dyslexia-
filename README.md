ReadRight Prototype
===================

This is a minimal prototype for ReadRight (AI tool for dyslexic and slow learners).
It includes a static frontend (index.html) and a FastAPI backend that simulates text simplification
and speech analysis (for demo purposes).

What this prototype does:
- Simplify text using simple heuristics
- Record audio in the browser and upload it to the backend
- Backend simulates a transcription by perturbing words and returns 'errors' between expected and heard words

NOTES:
- This is a functional prototype for demo and UX testing only. Replace the simulated analysis with a real ASR and forced-alignment pipeline for production.
- The backend accepts CORS requests and allows any origin (for local testing).

How to run
----------

1) Install Python dependencies (recommended in a virtualenv):
    pip install fastapi uvicorn python-multipart

2) Run the backend:
    python app.py
   The backend will start on http://localhost:8000

3) Serve the frontend static files:
   - For best results, serve the frontend from a local HTTP server:
     cd frontend
     python -m http.server 5500
     Then open http://localhost:5500 in your browser and open index.html

   - If you open the file directly (file://), some browsers restrict microphone access.

Security & Privacy
------------------
- The backend currently saves uploaded audio to an 'uploads' folder. Delete uploaded files regularly.
- For real deployments:
  - Use HTTPS
  - Store minimal data and obtain parental consent
  - Prefer on-device processing for audio if possible
  - Implement authentication for teachers/parents
"# AI-for-Dyslexia-" 
