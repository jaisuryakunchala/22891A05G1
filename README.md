# URL Shortener (Node.js + Express)

A small URL-shortening service. Send a long URL to the API and get back a short link that redirects to the original. You can also choose your own custom alias.

## Features
- `POST /shorten` creates a short link, using a generated ID or your own custom alias
- `GET /:shortId` redirects to the original URL
- Rejects missing URLs and duplicate aliases with `400 Bad Request`
- Returns `404` for unknown short links
- CORS enabled, so the included web page can call the API

## Tech stack
Node.js · Express · shortid · CORS · HTML/JavaScript frontend

## Run locally
```bash
npm install
node server.js
# API runs at http://localhost:5000
```

## Example
```bash
curl -X POST http://localhost:5000/shorten \
  -H "Content-Type: application/json" \
  -d '{"originalUrl": "https://github.com", "customAlias": "gh"}'
# -> {"shortUrl": "http://localhost:5000/gh", "originalUrl": "https://github.com"}
```

## Next steps
- Store links in MongoDB or MySQL instead of memory
- Add click counts and link expiry
