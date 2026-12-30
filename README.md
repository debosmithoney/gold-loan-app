# Gold Deposit Management

A React Native prototype for exploring a multi-role gold deposit workflow, including request submission, evaluation and status tracking. It uses a local mock REST backend rather than a production financial system.

**React Native 0.74 · Expo SDK 51 · TypeScript · Axios · JSON Server**

## Workflow

| Role | Screen flow |
| --- | --- |
| Customer | KYC-style form, deposit request and application status |
| Employee | Verification and gold evaluation screens |
| Government reviewer (simulated) | KYC review screen |

## Architecture

```mermaid
flowchart LR
    UI[Expo / React Native screens] --> API[Axios service layer]
    API --> Mock[JSON Server]
    Mock --> DB[(Mock db.json)]
    UI --> Auth[Local auth context]
```

| Directory | Responsibility |
| --- | --- |
| [`frontend`](frontend) | Mobile application, navigation, components and API client |
| [`backend`](backend) | JSON Server dependency and mock data |

## Local setup

Install Node.js and npm. The project uses separate dependency sets for frontend and backend.

Start the mock API from the repository root:

```bash
cd backend
npm ci
npx json-server db.json --port 3000
```

In `frontend/src/services/api.ts`, update `BASE_URL` to the API host reachable by your device or emulator (for example, `http://localhost:3000` for a local web client). Physical devices require the development machine's LAN address.

Start the Expo app in a second terminal:

```bash
cd frontend
npm ci
npm start
```

Use the Expo development menu to open a supported device or simulator. This is an older Expo project; dependency compatibility may require maintenance. Setup is based on the checked-in configuration and has not been runtime-verified.

## Important limitations

This project demonstrates UI and API workflow integration, not production-grade identity or financial processing. Login is simulated against mock data; role navigation is not server-side authorization. Use synthetic demonstration values only — never real identity documents, passwords, KYC details or financial records.

Production work would require secure backend authentication and authorization, validated APIs, protected storage, audit controls, reconciliation and automated testing.
