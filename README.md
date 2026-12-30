# Content Calendar Agent

A mobile-friendly, single-page content calendar generator built with HTML, CSS and JavaScript. It uses the Groq API to create an editable social media calendar and stores the calendar in your browser.

## Features

- Generate 7, 15 or 30 days of social media ideas
- Supports Instagram, Facebook and YouTube
- Supports English, Hindi and Hinglish
- Uses a content description to guide every generated post
- Edit every generated cell
- Regenerate one day at a time
- Copy captions
- Download the calendar as CSV
- Save/load the calendar with `localStorage`
- API key stays in the current browser tab and is never saved

## Run locally

1. Clone or download this repository.
2. Open `index.html` in a modern browser.

The app uses the Groq API from the browser, so it requires a valid Groq API key and a browser/network configuration that allows requests to `api.groq.com`.

## Groq API key

1. Create a Groq API key in the Groq Console.
2. Paste it into the password field in the app.
3. The key is kept only in JavaScript memory for the current tab. It is not written to `localStorage`, cookies or a file.

Never publish your API key in source code or commit it to GitHub.

## Publish with GitHub Pages

1. Push this repository to GitHub.
2. Open the repository on GitHub.
3. Go to **Settings > Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the repository's default branch (usually `main`) and the `/ (root)` folder.
6. Click **Save**.

GitHub Pages will publish `index.html` at:

`https://<your-github-username>.github.io/<repository-name>/`

The deployment may take a minute. If the repository is private, GitHub Pages availability depends on your GitHub plan.

## Privacy and storage

- The calendar and form settings are saved in `localStorage` only when you click **Save Calendar** or generate a new calendar.
- The Groq API key is not saved.
- Clearing browser site data removes the saved calendar.
