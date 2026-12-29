# PharmaHub B2B — Frontend

React frontend for the PharmaHub B2B pharmacy marketplace.

## Tech

- React 19 + Vite 8
- Tailwind CSS 4 (via `@tailwindcss/vite`)
- React Router 7
- Axios with JWT token interceptor
- Oxlint for linting

## Getting Started

```bash
npm install
npm run dev       # start dev server
npm run build     # production build
npm run preview   # preview production build
npm run lint      # run oxlint
```

## Configuration

Create `.env.local` if the backend is not at the default location:

```env
VITE_API_URL=http://localhost:5000/api
```

`src/API/axiosConfig.js` reads `VITE_API_URL` (falling back to `http://localhost:5000/api`) and attaches the `Authorization: Bearer <token>` header from `localStorage` to every request.

## Structure

```
src/
├── API/                  # axiosConfig.js, endpoint.js (centralized route paths)
├── Context/AuthContext.jsx
├── components/common/    # ProtectedRoute
├── pages/
│   ├── auth/             # Login, Register
│   ├── home/             # Home
│   └── pharmacy/          # PharmacyDashboard
├── Routing.jsx           # Route definitions
├── App.jsx
└── main.jsx
```

## Routing

| Path        | Component                  | Access      |
|-------------|----------------------------|-------------|
| `/login`    | Login                      | Public      |
| `/register` | Register                    | Public      |
| `/`         | Home (inside ProtectedRoute)| Authenticated|

API endpoint paths are centralized in `src/API/endpoint.js`; update that file when backend routes change.

See the root project README for full stack documentation.
