# Note App

A clean Angular notes app with notebooks, rich text editing, search, sorting, and a trash view. The app uses `db.json` as a local JSON Server database during development.

<img width="1917" height="888" alt="image" src="https://github.com/user-attachments/assets/606d57d4-4d98-4aec-85ff-36ccc2392f7e" />

## Tech Stack

- Angular 17
- Bootstrap 5
- Quill / ngx-quill
- JSON Server for the local mock API

## Requirements

- Node.js 18 or newer
- npm

Check your versions:

```bash
node -v
npm -v
```

## Installation

From the project folder:

```bash
cd note-app
npm install
```

## Run the Database

The services in this app call `http://localhost:3000`, so start JSON Server on port `3000`:

```bash
npx json-server --watch db.json --port 3000
```

This exposes these local API endpoints:

```text
http://localhost:3000/notebooks
http://localhost:3000/notes
http://localhost:3000/deletedNotes
```

Keep this terminal running while using the app. Any notes, notebooks, or deleted items you create will be saved back into `db.json`.

## Run the App

Open a second terminal and start Angular:

```bash
npm start
```

Then visit:

```text
http://localhost:4200
```

## Useful Commands

```bash
npm start
```

Runs the app locally.

```bash
npm run build
```

Builds the production app into `dist/note-app`.

```bash
npm test
```

Runs the Angular unit tests.

```bash
npx json-server --watch db.json --port 3000
```

Runs the local database API.

## Working With db.json

`db.json` contains three main collections:

- `notebooks`: notebook folders shown in the app
- `notes`: active notes shown in Home and inside notebooks
- `deletedNotes`: notes and notebooks moved to Trash

You can reset the local app data by editing `db.json` directly, but keep the JSON structure valid. After manual edits, restart JSON Server so the API reloads the file cleanly.

Example note shape:

```json
{
  "id": "8145",
  "notebookId": "",
  "title": "Start",
  "text": "<p>Your note content</p>",
  "time": "2026-06-29T13:10:47.879Z",
  "img": "src/assets/images/allnotes.png"
}
```

## Development Notes

- Run JSON Server before using the app, otherwise note and notebook requests will fail.
- The Angular app runs on port `4200`.
- The mock API runs on port `3000`.
- Static images live in `src/assets/images`.
