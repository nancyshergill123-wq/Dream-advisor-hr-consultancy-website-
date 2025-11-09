# Dream Advisor HR Consultancy — Website Package

Included files:
- logo.svg — scalable logo (white & blue)
- index.html — single-file responsive homepage (references logo.svg)
- server.js — minimal Node.js/Express backend for handling applications and contact form
- package.json — dependencies
- .env.example — example env vars

## Quick start (local)
1. Install Node.js (v16+).
2. Copy `.env.example` to `.env` and set your SMTP and HR email credentials.
3. Run:
   ```bash
   npm install
   node server.js
   ```
4. Open http://localhost:3000 and place `index.html` and `logo.svg` in a `public/` folder or adjust server static path.

## Notes
- Validate file uploads and secure production secrets.
- Consider S3 for CV storage in production.
