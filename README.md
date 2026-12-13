# NetflixGPT

A Netflix-style movie browsing app built with React. It shows movies from TMDB and has a search box that asks OpenAI's GPT-3.5 for movie suggestions.

## Features

- Sign up and sign in with email and password (Firebase Authentication)
- Browse page with a muted trailer playing in the background, plus rows of movies from TMDB
- GPT search: describe what you want to watch, get five movie names from `gpt-3.5-turbo`, and see matching results from TMDB
- Interface text in English, Hindi, Spanish, French, Punjabi and Japanese
- Movie lists are kept in the Redux store, so they are not fetched again if already loaded

## Tech used

React 18 (Create React App), Redux Toolkit, React Router, Tailwind CSS, Firebase (auth and hosting config), TMDB API, OpenAI API

## Run it locally

You need Node.js, a [Firebase](https://firebase.google.com/) project with email/password sign-in turned on, a [TMDB](https://developer.themoviedb.org/reference/intro/getting-started) API read access token and an [OpenAI](https://platform.openai.com/) API key.

```bash
git clone https://github.com/palkingshuk/netflixgpt.git
cd netflixgpt/frontend
npm install
```

The app does not read a `.env` file. Set your own values in the code:

| File (in `frontend/src/utils`) | What to set |
| --- | --- |
| `constant.js` | `OPEN_AI_KEY`, which is empty by default. GPT search does not work without it. |
| `constant.js` | The TMDB token after `Bearer` in `API_options` |
| `firebase.js` | `firebaseConfig` for your Firebase project |

Then start it:

```bash
npm start
```

Open http://localhost:3000. Passwords need at least 8 characters with an upper-case letter, a lower-case letter and a digit.

**Do not commit your keys.** OpenAI is called directly from the browser, so anyone who can open a deployed copy can read the key. A public version should call OpenAI from a server.

## Project structure

```
frontend/src/
  components/   pages and UI parts (login, browse, GPT search)
  hooks/        fetch movies and trailers from TMDB
  utils/        Redux slices, Firebase, OpenAI, constants, translations
```

## Known limitations

- The "Up Coming Movies" row stays empty because of a typo (`lenght`) in `hooks/useUpcomingMovies.js`.
- The "Top Rated Movies" row does not load in a production build. The hook returns the fetch function instead of calling it. It can still load in development, where React Strict Mode runs effects twice.
- GPT search shows no message when a request fails.
- The Play, More Info and mute buttons, and most of the profile menu, do nothing yet.

## Credits

The original README of this project pointed to [rachitsgh/NetflixGPT](https://github.com/rachitsgh/NetflixGPT) and named Rachit Pathak as the contact. It also had these links:

- [Project demo video](https://youtu.be/cJWigtUCOAg)
- [High level design](https://docs.google.com/document/d/1MRehXp7JD-H75svdetxAA1FSRX53Kw5fxd2pwIscPZE/)
- [Low level design](https://docs.google.com/document/d/1AYPz0O5CtxGiedfSvLvJaGWHzmupCpC1FrryovQ06p0/edit?usp=sharing)

This project is not affiliated with Netflix.
