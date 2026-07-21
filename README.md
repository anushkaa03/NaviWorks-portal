# Navikenz Internal Solutions Portal

A single-page prototype for showcasing Navikenz's internal products and solutions.

⚠️ **This is a frontend-only prototype.** Authentication and access control are simulated using `localStorage` and are **not secure**. Do not use this as-is for anything beyond internal demos. See "Before Production" below.

---

## What's in this repo

| File | Purpose |
|---|---|
| `index.html` | The entire portal — HTML, CSS, and JavaScript in one file |
| `staticwebapp.config.json` | Azure Static Web Apps configuration (routing, and later, auth rules) |
| `README.md` | This file |

---

## Running it locally

No build step needed. Just open `index.html` in a browser, or serve it with any static server:

```bash
# Option 1: just double-click index.html

# Option 2: quick local server (optional)
python3 -m http.server 8080
# then visit http://localhost:8080
```

---

## Testing the demo flows

Click **"Sign in with Microsoft"** on the login screen, then use the demo persona buttons:

- **Login as Admin — Swati / Ritesh** → full access, including the Admin Dashboard
- **Login as Regular Employee** → browses solutions, no admin access
- **Login as Unauthorized User** → redirected to the Access Denied screen, can submit an access request

All data (users, requests, solutions) is stored in your browser's `localStorage`, so it persists across refreshes but is local to your browser only — it will not sync between devices or team members. This is expected for a prototype; see below for the production plan.

---

## Deploying to Azure Static Web Apps (free)

1. Push this repo to GitHub (see "Pushing this repo to GitHub" below).
2. In the Azure Portal, go to **Static Web Apps → Create**.
3. Choose the **Free** plan for now (or **Standard**, once you're ready to add real Entra ID auth — see below).
4. Connect it to this GitHub repository and branch (usually `main`).
5. Leave the build presets as "Custom" with:
   - App location: `/`
   - Output location: *(leave blank)*
6. Azure will create a GitHub Actions workflow automatically and deploy the site — you'll get a live `*.azurestaticapps.net` URL within a couple of minutes.
7. Every future push to `main` auto-redeploys.

---

## Pushing this repo to GitHub

If you haven't already created the GitHub repo:

1. Go to [github.com/new](https://github.com/new) and create a new repository (e.g. `navikenz-solutions-portal`). Choose **Private** since this is internal.
2. Then, from this folder, run:

```bash
git init
git add .
git commit -m "Initial commit: Navikenz Solutions Portal prototype"
git branch -M main
git remote add origin https://github.com/<your-org-or-username>/navikenz-solutions-portal.git
git push -u origin main
```

Replace `<your-org-or-username>` with your actual GitHub org or username.

---

## Before Production — What Must Change

This prototype uses several `// DEMO ONLY` shortcuts that must be replaced before real internal employees use it:

1. **Authentication**: Replace the "Sign in with Microsoft" demo persona picker with real Microsoft Entra ID login. On Azure Static Web Apps **Standard** plan, this is built in — configure it in `staticwebapp.config.json` using the `aad` identity provider, and update `allowedRoles` on routes like `/admin*` to require an authenticated/admin role.
2. **Backend/database**: Replace all `localStorage` reads/writes (users, access requests, solutions) with real API calls — e.g. Azure Functions (bundled with Static Web Apps) backed by Azure Table Storage or Cosmos DB.
3. **Admin authorization**: The `ADMIN_EMAILS` list and `isAdmin()` check in `index.html` are client-side only and can be bypassed by anyone editing the page source. Admin checks must be enforced server-side (in your Azure Functions API) as well.
4. **Access requests & approvals**: Move the pending-request queue and approval logic into the backend so it survives across devices/users instead of being per-browser.

## Recommended Production Architecture

- **Hosting**: Azure Static Web Apps (Standard plan)
- **Auth**: Microsoft Entra ID (built-in `aad` provider)
- **Data**: Azure Table Storage or Cosmos DB (free/low-cost tier) for users, access requests, and solutions
- **API**: Azure Functions (bundled with Static Web Apps, in an `/api` folder) for approve/reject, add/remove user, and solution CRUD

---

## Customizing

- **Logo**: replace the placeholder `<div>` logo blocks in `index.html` (search for `LOGO PLACEHOLDER`) with your actual `<img>` tag.
- **Products**: edit the `DEFAULT_SOLUTIONS` array in the `<script>` section (search for `EASY CUSTOMIZATION AREA`), or use the Admin Dashboard's "Manage Solutions" tab once the site is running.
- **Admins**: edit the `ADMIN_EMAILS` array, or use "Make Admin" / "Remove Admin" in the Admin Dashboard's user table.

---

© 2026 Navikenz. Internal Use Only.
