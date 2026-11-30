# AssetSync — Frontend

React frontend for AssetSync, a resource and equipment allocation interface.

## Features visible in the application
- Resource catalog
- Equipment booking
- Location booking
- Batch processing
- Master calendar
- Login interface
- Dark dashboard theme

## Tech stack
- React 19
- Vite
- Material UI
- Emotion
- Axios

## Getting started
Requires Node.js and npm.

```bash
npm install
npm run dev
```

## Available scripts
```bash
npm run build
npm run preview
npm run lint
```

## Project structure
- `src/components/` — shared interface components
- `src/views/` — application views
- `src/App.jsx` — app shell, theme and view navigation

## Backend
This frontend is paired with the AssetSync Spring Boot backend. Configure the API base URL according to the frontend source and ensure the backend is running before testing API-dependent workflows.
