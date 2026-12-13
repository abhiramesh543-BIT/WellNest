# Stride Fitness App

Stride is a responsive fitness planning website with a small backend for saving profile settings, workout logs, check-ins, and editable site copy.

## Languages and tools

- **Frontend:** HTML, CSS, and vanilla JavaScript
- **Backend:** Node.js (JavaScript), using built-in modules only
- **Storage:** A JSON file in `data/state.json` on the computer running the server; browser storage is also used as a fallback

## Run on another computer

1. Install Node.js 18 or newer from [nodejs.org](https://nodejs.org/).
2. Extract this ZIP file.
3. Open a terminal in the extracted `stride-fitness-source` folder.
4. Run `npm start` (or `node server.mjs`).
5. Open `http://127.0.0.1:3000` in a browser on that computer.

The app has no package dependencies to install. The backend listens on `127.0.0.1` by default and keeps data on the server computer. To change the port, set `PORT` before starting the server.

## Project files

- `public/index.html` — complete responsive frontend and app interactions
- `server.mjs` — static web server and JSON API
- `package.json` — project metadata and start command
- `data/` — backend creates `state.json` here after the first save

## API routes

- `GET /api/health` — server status
- `GET /api/state` — saved app data and site copy
- `PUT /api/state` — save app data and site copy

## Notes

The app provides general wellness guidance, not medical advice, diagnoses, or medication prescriptions. The BMI calculator is for adults aged 20 and older and is a screening estimate only. The app is not configured for public internet hosting or multi-user accounts; its JSON storage is intended for a personal local run.
