# Vibecast: Movie and Game Discovery Platform

[Live Demo](https://vibecast-entertainment.onrender.com/) | [GitHub Repo](https://github.com/azad12614/Vibecast)

Vibecast is a single-page application (SPA) for discovering movies and games. It fetches data from TMDB and RAWG and includes a small Color Matching game. The repository also contains a separate Express and MongoDB API in `Server/`.

## Features

- **Movies and Games:** Lists trending movies from TMDB and popular games from RAWG.
- **Search:** Debounced search on the Movies and Games pages.
- **Color Matching Game:** A small browser game at `/games/color-matching`.
- **Client-Side Routing:** Navigation between Home, Movies, Games, and Color Matching with React Router DOM.
- **Loading and Error States:** Spinner while data loads, plus error messages when a request fails.
- **Responsive Design:** Layout for desktop, tablet, and mobile screens.

## Tech Stack

The project has two separate npm packages.

| Part       | Category         | Technology                       | Description                                             |
| :--------- | :--------------- | :------------------------------- | :------------------------------------------------------ |
| **Client** | UI               | React 18                         | Core UI library.                                        |
| **Client** | Build Tool       | Vite 4                           | Development server and production bundler.              |
| **Client** | Styling          | Tailwind CSS 3 (daisyUI 4)       | Utility-first CSS with daisyUI components.              |
| **Client** | Routing          | React Router DOM 6               | Client-side routing.                                    |
| **Client** | Icons and Hooks  | react-icons 4, react-use 17      | Icons and the `useDebounce` hook.                       |
| **Client** | Data             | TMDB and RAWG APIs               | Fetched with the browser Fetch API.                     |
| **Server** | Runtime          | Node.js                          | Runs the Express API.                                   |
| **Server** | API Framework    | Express 4                        | HTTP endpoints for products, team members, and contact messages. |
| **Server** | Database         | MongoDB (mongodb driver 6)       | Stores products, team members, and inbox messages.      |
| **Server** | Middleware       | cors, dotenv                     | Cross-origin access and environment variables.          |

Note: the Client does not call the Server. The Server exposes its own endpoints and is not required to run the movie and game pages.

## Project Structure

```text
Vibecast/
  Client/   React + Vite frontend
  Server/   Express + MongoDB API
```

## Installation and Local Setup

Node.js and npm are required for both packages.

### Client

```bash
cd Client
npm install
```

Create a `.env` file in `Client/`:

```bash
VITE_TMDB_MOVIE_API_KEY="YOUR_TMDB_API_KEY_HERE"
VITE_RAWG_GAME_API_KEY="YOUR_RAWG_API_KEY_HERE"
```

Start the development server from `Client/`:

```bash
npm run dev
```

The app runs at http://localhost:5173.

### Server (Optional)

```bash
cd Server
npm install
```

Create a `.env` file in `Server/`:

```bash
DB_USER="YOUR_MONGODB_USER"
DB_PASS="YOUR_MONGODB_PASSWORD"
PORT=3000
```

Start the server from `Server/`:

```bash
npm start
```

The server runs at http://localhost:3000.

## Building for Production

Run the build from `Client/`. The output goes to `Client/dist`.

```bash
npm run build
```

## Contribution

Abdullah Al Azad
