# captcha-challenge

A test project that adds an hCaptcha check before redirecting a user to a URL.

## Parts

- **`backend/`**: an Express server. It serves the built frontend from `public/`, and it exposes `/generate-challenge`, which creates a token for a redirect URL.
- **`site/`**: a Svelte and Vite frontend. It shows the hCaptcha widget and, once the check passes, a button that continues to the redirect URL.

## Running

```sh
cd backend && npm install && node index.js    # serves on the port set in index.js
cd site && npm install && npm run dev         # frontend development server
```

## Known issues

- `/generate-challenge` saves the challenge with `verified: true` and a redirect of `https://google.com`, whatever the caller passes. The check is bypassed and the redirect is not the one requested.
- The host name `verify.skeltronix.xyz` is hard-coded in the backend.
- The hCaptcha site key is hard-coded in the frontend.
- `site/README.md` is the Svelte template text.
