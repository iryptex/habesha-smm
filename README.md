# Habesha SMM

Frontend prototype for the Habesha SMM project.

## Project structure

- `docs/index.html` — public landing website; this is the page selected for GitHub Pages deployment.
- `previews/dashboard.html` — customer dashboard preview, kept outside the deployed Pages folder.
- `previews/admin-preview.html` — admin panel preview, kept outside the deployed Pages folder.
- `DEPLOYMENT.md` — deployment instructions.
- `.gitignore` — ignores local secrets and future Node.js build artifacts.

The duplicate website and admin HTML files were identical, so only one copy of each is included.

## Current status

This is a **frontend prototype**, not a production SMM platform.

The current pages contain sample/demo data. Login, registration, order submission, deposits, provider synchronization, and admin actions are not connected to a real backend. Some interactions only display preview messages or update in-memory sample data.

Do not enter real customer information, payment details, passwords, or provider API keys into this prototype.

**Security warning:** the admin preview has no authentication or authorization. It is intentionally kept outside the `docs` folder so it is not included in the GitHub Pages deployment. Do not use it for real administration.

## Preview locally

1. Open this folder in Visual Studio Code.
2. Open `docs/index.html` in a browser, or use the VS Code Live Server extension.
3. Open `previews/dashboard.html` to inspect the customer dashboard.
4. Open `previews/admin-preview.html` to inspect the admin preview.

## GitHub Pages

Configure GitHub Pages to deploy from the `main` branch and the `/docs` folder. This publishes only `docs/index.html` as the website.

GitHub Pages only hosts static frontend files. It does not run Node.js, Express, background jobs, or a database.

## Planned production architecture

- Frontend: current HTML/CSS/JavaScript, later improved as needed
- Backend: Node.js + Express
- Database: PostgreSQL or another selected database
- Authentication: server-side sessions or secure token-based authentication
- Payment integration: verified payment provider, with secrets stored only on the server
- SMM provider integration: server-side API calls; never expose provider keys in browser JavaScript
- Hosting: static frontend hosting plus a separate backend/database host

## Before production

- Implement and test authentication and authorization.
- Move balances, prices, order creation, and payment verification to trusted server-side logic.
- Validate all user input on the server.
- Add database backups, logging, rate limiting, and HTTPS.
- Review applicable local laws and provider/payment terms.
