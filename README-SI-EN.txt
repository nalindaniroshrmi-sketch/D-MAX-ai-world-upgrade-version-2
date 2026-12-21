# D MAX AI WORLD — Chatbot Upgrade

## What is included
- `index.html`: refreshed version of the existing portfolio design.
- `profile-photo.png` and `assets/dmax-profile.png` references are intentionally kept unchanged.
- The original three project cards and detail pages are retained:
  1. AI Exam Trainer
  2. Sketch-to-3D Character
  3. Maths Coach
- About section identifies Dithnal as a Child AI Creator.
- Floating D MAX AI Assistant chat window.
- `backend/`: secure Node.js API server using the OpenAI Responses API.

## Important: existing images
Do not delete or rename your existing image files in the GitHub repository. This `index.html` keeps the original image paths:
- `profile-photo.png`
- `assets/dmax-profile.png`

If your repository only has one of these image paths, keep the existing working file and make the About image `src` match the exact path already used by your live About photo. Do not upload a replacement photo if you want the original preserved.

## Step 1 — Update the website
1. Download/keep a backup copy of your current GitHub `index.html`.
2. Replace only the repository's `index.html` with this new `index.html`.
3. Do not delete `profile-photo.png`, the `assets` folder, or any existing image files.
4. Commit the change and wait for GitHub Pages to publish.

## Step 2 — Deploy the AI backend
GitHub Pages hosts static files only; it cannot run this Node.js backend. Deploy the `backend` folder to a Node.js hosting service that supports environment variables.

In the backend hosting settings, set:
- `OPENAI_API_KEY`: your private API key
- `OPENAI_MODEL`: `gpt-5.5` (or a model available to your API project)
- `FRONTEND_ORIGIN`: `https://nalindaniroshrmi-sketch.github.io`

Do not put the API key in `index.html`, GitHub repository files, screenshots, or public messages. Ask a parent/teacher to help with API account setup and any billing settings. API usage may cost money.

The backend start command is `npm start`. It exposes:
- `GET /health`
- `POST /api/chat`

## Step 3 — Connect the website
After the backend has been deployed, open `index.html` and replace:
`https://YOUR-BACKEND-DOMAIN.example.com`
in `API_BASE_URL` with the backend's real HTTPS base URL. Commit that one-line change to GitHub.

## Test
Open the published website, tap the gold ✦ button at the bottom-right and send a simple question such as:
`Can you explain fractions for Grade 6?`

If the chat says the AI connection is not configured, the backend URL has not been set yet. If it says the service is unavailable, check backend logs and the environment variables.

## Privacy and safety
The sample backend limits request size and frequency, keeps the API key server-side, and does not save chat messages to a database. Visitors should not enter personal information. Add stronger abuse protection and adult oversight before opening the chatbot widely to students.


## New uploaded creator image
- `assets/dithnal-creator-desk.png` is the newly supplied image.
- It is displayed as a separate "My Creative Space" section on Home.
- It does NOT replace the existing profile photo.
- Keep all existing profile image files and their original names/paths.
- Main navigation remains exactly: Home, Projects, About, Contact.
- Projects remain exactly three: AI Exam Trainer, Sketch-to-3D Character, Maths Coach.
