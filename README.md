## MERN Movies App

A simple MERN stack movie application (backend + React + Vite frontend).

Author: [THARUN KUMAR]

Summary
-------

This repository contains a Node/Express backend and a React frontend (Vite).

What I checked
--------------

- Searched the repository for credit/author/license strings.
- Checked `package.json` files and any README files.

Findings
--------

- No explicit author or credit lines were found in source file headers.
- Root `package.json` contains a license field: `"license": "ISC"` and an empty `author` field.
- Frontend `package.json` does not include an `author` field.
- Frontend contains a small template `README.md` (React + Vite template) with no credits.

If you want a specific credit line added, provide the exact name and any acknowledgements and I will update the README.

Quick start (development)
-------------------------

Requirements: Node.js (v16+ recommended), npm

1. From the project root, install dependencies and run both services:

```powershell
npm install
npm run fullstack
```

This runs the backend (nodemon) and the frontend (Vite) concurrently. The frontend lives in the `frontend` folder.

Backend
-------

- Entry point: `backend/index.js`
- Environment: create a `.env` in the project root with values the backend expects (for example `MONGO_URI`, `JWT_SECRET`, etc.). Check `backend/config/db.js` and controllers for env var usage.

Frontend
--------

- Frontend folder: `frontend/`
- To run frontend only:

```powershell
cd frontend; npm install; npm run dev
```

Credits & License
-----------------

- License: ISC (from root `package.json`).
- No other explicit credits were found in the project files. If this project was originally created from a template (Vite + React), the frontend README notes the Vite React template.


