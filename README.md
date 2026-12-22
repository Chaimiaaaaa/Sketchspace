# Sketchspace

Live site: [chaimiaaaaa.github.io/Sketchspace](https://chaimiaaaaa.github.io/Sketchspace)

Backend: [sketchspace-server](https://github.com/yukistillalive/sketchspace-server) 

![Sketchspace](public/screenshot-gallery.png)

## Description

Sketchspace is a collaborative collage and drawing web app. Users search for photos on Unsplash, drop them onto a canvas together with simple shapes, cut the photos into those shapes, and draw on top with different brushes. A canvas can be kept private or shared, and everyone who opens a shared canvas draws on it at the same time: every line, photo and shape shows up for the others in real time.

## Features

- **Collage canvas**: drag photos and shapes (triangle, star, circle, square) onto the canvas, then move, resize, rotate and delete them.
- **Cut photos into shapes**: place a shape over a photo and "mask" it to cut the photo into that shape, or fill the shape with a colour.
- **Drawing**: pencil and pen brushes with adjustable colour, width and opacity, plus an eraser.
- **Photo search**: search Unsplash by keyword and filter by orientation and colour. Photographers are credited on the canvas, as Unsplash requires.
- **Real-time collaboration**: everyone on a shared canvas sees each other's lines, photos and shapes immediately, and how many people are drawing right now.
- **Sharing**: make a canvas public in the Gallery or keep it private; others can also join a shared canvas by its id.
- **My Work and folders**: your own canvases, which you can sort into folders by dragging cards onto folder tabs.
- **Accounts**: sign up with email and password or Google, or continue as a guest. Profile page with name, email, profile picture upload and account deletion.

## Technology stack

- [React](https://react.dev/) with [TypeScript](https://www.typescriptlang.org/), built with [Vite](https://vite.dev/)
- [MobX](https://mobx.js.org/) and [mobx-react-lite](https://mobx.js.org/react-integration.html) for the model
- [React Router](https://reactrouter.com/) (hash routing, so URLs look like `#/gallery`)
- [Konva](https://konvajs.org/) / [react-konva](https://konvajs.org/docs/react/) on top of the HTML Canvas API for the drawing board
- [socket.io-client](https://socket.io/) for live drawing
- [Unsplash API](https://unsplash.com/developers) for the photo search
- [Google Identity Services](https://developers.google.com/identity/gsi/web) for Google sign-in
- [GitHub Pages](https://pages.github.com/) + GitHub Actions for deployment

## Architecture

### Overview

The frontend follows the **Model-View-Presenter (MVP)** architecture:

<img width="2844" height="760" alt="image" src="https://github.com/user-attachments/assets/05be99be-5ff2-4f48-b38c-82061aefaeff" />

## File structure

```
Sketchspace/
├── .github/workflows/deploy.yml   Builds and publishes the site to GitHub Pages
├── .env.example                   Template for your local keys
├── .env.development               Server address for npm run dev
├── .env.production                Server address and Google client id for the deployed site
├── index.html
├── style.css                      All styles
├── vite.config.js
├── public/                        Static files (favicon)
└── src/
    ├── index.tsx                  Entry point
    ├── api/                       Everything that talks to the outside world
    │   ├── canvasSource.ts        REST: canvases, lines, photos/shapes, login token, owner tokens
    │   ├── folderSource.ts        REST: folders
    │   ├── authSource.ts          REST: register, login, session, profile, profile picture
    │   ├── socketSource.ts        socket.io: joining a canvas and live changes
    │   ├── unsplashSource.ts      Unsplash photo search
    │   └── googleauthSource.ts    Google sign-in button
    ├── model/
    │   ├── mobxReactiveModel.ts   Combines the parts below into one observable model
    │   ├── userModel.ts           Accounts, login, profile
    │   ├── galleryModel.ts        Gallery, My Work, folders
    │   ├── canvasModel.ts         Tools, photos, shapes, cutouts, photo search
    │   ├── openCanvasModel.ts     The open canvas, live connection, lines
    │   ├── toastModel.ts          Toast messages
    │   └── types.ts               Shared types
    ├── reactjs/                   Presenters (one per page, plus sidebar and toast) and the router
    ├── views/                     Views
    │   └── canvas/                Canvas page views
    │       └── nodes/             One file per element type on the board (photo, shape, cutout, line)
    └── utils/                     Helpers: geometry, shape paths, brush styles, image resizing,
                                   PNG export, date formatting, promise state
```

## Data Source

- **Sketchspace server**: data, accounts and live drawing.
- **Unsplash API**: photo search with orientation and colour filters.
- **Google Identity Services**: Google sign-in.

## Running locally

```bash
npm install
```

```bash
cp .env.example .env
```

Then fill in `.env`:

```
VITE_UNSPLASH_ACCESS_KEY=your_unsplash_access_key_here
VITE_GOOGLE_CLIENT_ID=your_google_client_id_here
```

```bash
npm run dev
```

## End-to-end tests

Run the suite with `npm run test:e2e`. Playwright builds the E2E bundle and serves
it with Vite preview at `http://127.0.0.1:4173`, proxying API/socket traffic to
the local backend at `http://localhost:3000`. Failure screenshots, videos, and
traces are retained.
Use `npx playwright show-report` to inspect the HTML report or
`npx playwright show-trace test-results/<test>/trace.zip` to inspect a trace or `npx playwright test --ui` to open the visual interface.

Account journey tests generate unique credentials, sign up and log in, update
the profile where relevant, and delete the created account in `finally` cleanup.
These tests require a local backend and a test database that permits creating
and deleting users. Do not point disposable-account tests at production data.
Collaboration creates a temporary guest-owned board and verifies synchronization
across two browser contexts. Sketchspace has no checkout or payment flow, so
there is no checkout journey to automate.

## Collaboration

- Yuewei He: frontend (MVP structure, pages, canvas tools, backend integration, folders, TypeScript migration, GitHub Pages deployment)
- Yue Zhu: real-time collaboration (socket.io), canvas data, Docker and server hosting
- Thuy An Nguyen: authentication (email/password, Google, sessions), profile pictures
- Maryam Khan: REST API for canvases and lines, UI and interaction design