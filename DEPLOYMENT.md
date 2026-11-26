# Deployment guide — Habesha SMM

## Phase 1: Publish the public frontend preview

This deploys only the public landing page. Dashboard and admin preview files are kept outside `docs/`.

1. Extract the ZIP file.
2. Open the extracted `habesha-smm-github-ready` folder in Visual Studio Code.
3. Create a new GitHub repository named `habesha-smm`.
4. Upload the contents of this project folder to the repository's `main` branch. Keep the `docs` and `previews` folders.
5. In GitHub, open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select the `main` branch and the `/docs` folder, then save.
8. Wait for the deployment to finish. GitHub will show the website URL in Settings → Pages.

The public homepage is `docs/index.html`. The dashboard and admin preview pages are not part of the Pages deployment.

## GitHub upload from VS Code

1. Open the project folder in VS Code.
2. Open Source Control.
3. Choose **Initialize Repository** if prompted.
4. Stage the files and commit with a message such as `Initial Habesha SMM frontend`.
5. Choose **Publish Branch** and follow GitHub's sign-in/repository prompts.

You can also upload the extracted files through GitHub's website if you prefer.

## Important limitations

GitHub Pages serves static files. It cannot run Node.js/Express, scheduled jobs, or a database. The current login, order, deposit, and provider functions are demo-only. The admin preview is not protected and must not be used for real administration.

## Phase 2: Production platform

After the backend has been built and tested:

1. Build a Node.js/Express API.
2. Connect a database and implement server-side authentication and roles.
3. Move order pricing, balance changes, deposits, and provider API calls to the backend.
4. Keep payment/provider API keys in server environment variables, never in HTML or browser JavaScript.
5. Deploy the backend to a Node.js-capable host and provision the database.
6. Configure environment variables and HTTPS.
7. Point the frontend to the backend API using a production API base URL.
8. Test login, order creation, payment verification, provider callbacks, backups, and admin authorization before launch.
9. Configure the domain's DNS records for the frontend and backend.

Do not launch real payments or accept customer funds while payment verification, server-side security, and required legal/provider checks are incomplete.
