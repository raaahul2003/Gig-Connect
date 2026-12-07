# GigConnect – Frontend

A React-based web application for **GigConnect**, a smart micro-task marketplace that connects clients who need tasks completed with freelancers looking for work. The frontend provides separate experiences for clients, freelancers, and administrators.

## Project links

- **Frontend repository:** https://github.com/raaahul2003/Gig-Connect
- **Backend repository:** https://github.com/raaahul2003/Gig-connect_Backend

> This README describes the frontend source. Feature availability in a deployed environment depends on the corresponding backend services and environment configuration.

## Key features

### Public and authentication
- Public landing and task-browsing pages.
- Registration, login, email verification and password-reset flows.
- Google sign-in integration.
- Shared layouts, navigation and notifications.

### Client
- Client dashboard.
- Create and manage tasks.
- Review freelancer applications and update application status.
- View active work and review submitted work.
- View payment history and reviews.
- Manage profile and account settings.

### Freelancer
- Browse tasks and view task details.
- Submit proposals and bid amounts.
- Track applications and active work.
- Submit completed work.
- View submissions and earnings.
- Manage profile.

### Admin
- Admin dashboard.
- User management.
- Task moderation.
- Dispute management.
- Transaction overview.
- Platform settings.

### Additional integrations
- AI-assisted proposal generation.
- AI-assisted task-description generation.
- Messaging and notifications.
- Cloud-hosted media and file workflows.
- Razorpay checkout flow (backend payment integration is configured for test-mode use according to the project owner).

## Technology stack

| Area | Technology |
|---|---|
| UI | React 19 |
| Build tool | Vite |
| Styling | Tailwind CSS 4 |
| Routing | React Router |
| State management | Redux Toolkit, React Redux |
| HTTP client | Axios |
| Google sign-in | `@react-oauth/google` |
| Icons | Lucide React, React Icons |
| Notifications | React Toastify, Sonner |
| Markdown rendering | React Markdown |
| Analytics | Vercel Analytics |

## Architecture

The frontend is a single-page React application. React Router manages navigation, Redux Toolkit manages shared application state, and Axios communicates with the Express API.

```text
Browser
  |
  v
React application (Vite)
  |
  +-- React Router: page navigation
  |
  +-- Redux Toolkit: shared state
  |
  +-- Axios: HTTP requests
          |
          | API URL from VITE_API_URL
          | JWT Authorization header where required
          v
      GigConnect Express API
          |
          v
        MongoDB
```

## Project structure

The following is a simplified view of the application structure:

```text
client/
├── public/
├── src/
│   ├── api/
│   ├── components/
│   ├── layouts/
│   ├── pages/
│   │   ├── admin/
│   │   ├── auth/
│   │   ├── client/
│   │   ├── freelancer/
│   │   ├── public/
│   │   └── shared/
│   ├── services/
│   └── App.jsx
├── index.html
├── package.json
└── vite.config.js
```

Folder and component names may evolve as the project is developed.

## Requirements

- Node.js compatible with the Vite version used by this project.
- npm.
- Access to a running GigConnect backend API.

## Installation and local development

1. Clone the frontend repository:

   ```bash
   git clone https://github.com/raaahul2003/Gig-Connect.git
   cd Gig-Connect
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the frontend root:

   ```env
   VITE_API_URL=http://localhost:5001/api
   VITE_GOOGLE_CLIENT_ID=your_google_oauth_client_id
   ```

   Use the correct API URL for your backend deployment. Never commit real credentials.

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL printed by Vite (usually `http://localhost:5173`).

## Available scripts

| Command | Description |
|---|---|
| `npm run dev` | Start Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Environment variables

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | Base URL of the backend API, including `/api` |
| `VITE_GOOGLE_CLIENT_ID` | Google OAuth client ID used by the frontend |

Vite exposes variables prefixed with `VITE_` to browser-side code. Do not put private API secrets, database credentials, JWT secrets or payment secrets in frontend environment variables.

## Backend API integration

The frontend communicates with the backend through Axios. The backend API is mounted under `/api`.

Main API groups identified in the backend:

| API prefix | Purpose |
|---|---|
| `/api/auth` | Registration, login, Google authentication and account verification |
| `/api/tasks` | Browse, create and manage tasks |
| `/api/applications` | Freelancer applications and application status |
| `/api/submissions` | Work submissions and client reviews |
| `/api/payments` | Client payments and freelancer earnings |
| `/api/notifications` | Notifications and read status |
| `/api/messages` | Conversations and messages |
| `/api/ai` | AI proposal and task-description generation |
| `/api/users` | Profiles, settings and work history |
| `/api/admin` | Administration and moderation |
| `/api/disputes` | Dispute workflows |

For request methods, payloads, authorization requirements and response schemas, refer to the backend route and controller files. Do not assume that every endpoint is public.

## Screenshots

Add genuine screenshots from the running GigConnect application to the repository. Suggested locations:

```text
docs/
├── landing-page.png
├── client-dashboard.png
├── freelancer-dashboard.png
└── admin-dashboard.png
```

Then embed them here, for example:

```markdown
![GigConnect landing page](docs/landing-page.png)
```

Only include screenshots that reflect the current application. Hide personal data, email addresses, tokens and other sensitive information.

## Deployment

The frontend is a Vite application and can be deployed to a static hosting provider such as Vercel or Netlify.

Typical deployment configuration:

- **Build command:** `npm run build`
- **Output directory:** `dist`
- **Environment variable:** Set `VITE_API_URL` to the deployed backend API URL.
- Configure SPA rewrites so client-side React Router routes resolve to `index.html`.
- Configure the backend CORS allowlist to include the deployed frontend origin.

Deployment status and live URLs should be added here only after verifying the current deployment.

## Future improvements

- Add automated component and integration tests.
- Improve accessibility and keyboard navigation.
- Add loading, empty and error states consistently.
- Add pagination and filtering where appropriate.
- Add end-to-end tests for client-to-freelancer workflows.
- Improve frontend performance and route-level code splitting.
- Document reusable components and state slices.

## Security notes

- Never commit `.env` files or credentials.
- Do not expose private API keys in frontend code.
- Treat all browser input as untrusted and rely on backend authorization.
- Do not include real user information in screenshots or sample data.

## License

No open-source license is specified in the supplied project files. Add a license before permitting reuse or redistribution.
