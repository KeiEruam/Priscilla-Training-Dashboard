# Priscilla's TSR Training Operations Dashboard

A standalone interactive dark-themed dashboard prototype for managing TSR new hires, training topics, performance, and production readiness.

## Live deployment with GitHub Pages

1. Create a new GitHub repository.
2. Upload all files in this folder to the repository root.
3. Open **Settings > Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder.
6. Save.

GitHub will publish the dashboard at a URL similar to:

```text
https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/
```

## Local preview

Open `index.html` directly in a browser, or run:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## Demo administration password

```text
priscilla-demo
```

## Important security note

This repository is a frontend prototype. The demo password is checked in browser-side JavaScript and is not secure for production use. Zendesk and Jira tokens must never be added directly to this repository.

For production deployment, add a backend that provides:

- Secure authentication and server-side role checks
- Hashed passwords
- Encrypted API credentials
- Server-side Zendesk and Jira integrations
- Database persistence
- Audit logging
