# React Notes App

A simple notes application built with **React**, **Vite**, and **Tailwind CSS**. Create notes with a heading and description, view them as note cards, and delete them when they are no longer needed.

## Screenshot

![React Notes App screenshot](./assets/notes-app-screenshot.webp)

## Features

- Create notes with a heading and details.
- Display saved notes as individual cards.
- Delete individual notes.
- Persist notes in the browser using `localStorage`.
- Restore saved notes when the app is reopened or refreshed.
- Basic required-field validation to prevent empty submissions.
- Responsive layout for smaller and larger screens.

## Built With

- React
- JavaScript
- Vite
- Tailwind CSS
- Browser `localStorage`

## Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/AbWahid12345/react-notes-app.git
   ```

2. Enter the project directory:

   ```bash
   cd react-notes-app
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL printed in the terminal (Vite commonly uses `http://localhost:5173`).

## Build for Production

```bash
npm run build
```

Vite creates the production-ready files in the `dist` directory.

## Data Storage

Notes are stored in the browser's `localStorage` under the key `notes`. They remain available after refreshing the page in the same browser profile, but they are not synced between devices or browsers because this project does not use a backend database.

## Project Status

Completed as a learning project while studying React fundamentals, state management, form handling, array operations, and browser storage.
