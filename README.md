# Poodiest Backend

The backend is the REST API and security boundary for the Poodiest application. It is an Express 5 service that connects MongoDB, Firebase Admin, and Cloudinary.

Both the public frontend and admin frontend depend on this service.

## Role in the overall application

```text
frontend  ──┐
            ├── Axios + Firebase bearer token ──> Express API
admin     ──┘                                      |
                                                   +--> Firebase Admin
                                                   +--> MongoDB
                                                   +--> Cloudinary
```

- The public frontend uses `/api/user`, `/api/recipes`, and `/api/upload`.
- The admin frontend uses `/api/admin`.
- Firebase authenticates browser sessions.
- Firebase Admin validates the tokens sent by the browser.
- MongoDB stores persistent application data.
- Cloudinary stores uploaded recipe images.
- CORS controls which frontend origins may call the API.

## Project structure

```text
backend/
├── src/
│   ├── index.js            # Express entry point and middleware setup
│   ├── config/             # MongoDB, Firebase, and Cloudinary clients
│   ├── controllers/        # Route request and business logic
│   ├── middleware/         # Authentication, sanitization, rate limits
│   ├── models/             # Mongoose schemas and indexes
│   ├── routes/             # REST route definitions
│   └── utils/              # Validation and username helpers
├── test/security.test.js   # Security and validation unit tests
├── seed.js                 # Optional sample recipe seeding
├── package.json
└── .env                    # Local private environment configuration
```

## Setup

From the repository root:

```powershell
cd backend
npm ci
```

Create `backend/.env`:

```env
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/food_recipe
CORS_ORIGIN=http://localhost:5173,http://localhost:5174

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

FIREBASE_PROJECT_ID=your_firebase_project_id
ADMIN_EMAIL=approved.admin@gmail.com
FIREBASE_SERVICE_ACCOUNT_PATH=./poodiest-firebase-adminsdk-fbsvc-3f0cbc6901.json
```

Use MongoDB Atlas by replacing `MONGODB_URI` with an Atlas URI.

Firebase Admin credentials may instead be supplied with `FIREBASE_SERVICE_ACCOUNT_JSON` or `FIREBASE_CLIENT_EMAIL` plus `FIREBASE_PRIVATE_KEY`. Do not expose any service-account credentials in a frontend or commit the JSON key file.

## Running

Start MongoDB, then run:

```powershell
npm run dev
```

The API listens on `http://localhost:3000` by default.

Check health:

```text
GET http://localhost:3000/health
```

`npm start` performs the same process startup and is intended for hosted environments.

## Startup flow

`src/index.js` performs this sequence:

1. Loads environment variables.
2. Validates production CORS and optional trusted-proxy settings.
3. Connects to MongoDB.
4. Creates Mongoose indexes.
5. Configures Helmet and CORS.
6. Installs request IDs and in-process rate limiters.
7. Mounts upload, admin, user, and recipe routes.
8. Starts listening on port `3000` or `PORT`.

## Authentication and authorization

The middleware in `src/middleware/auth.js` supports:

- Standard Firebase bearer-token verification.
- Revocation-aware verification for state-changing operations.
- Google-only sign-in enforcement.
- Automatic MongoDB user creation or linkage on a valid authenticated request.
- Account removal and access-request statuses.
- Backend admin-email verification.

Protected requests use:

```text
Authorization: Bearer <Firebase ID token>
```

For public app access, the first valid Google request provisions a MongoDB user with a unique case-insensitive username. For admin routes, the Firebase email must match `ADMIN_EMAIL`; the frontend email check is only a convenience.

## Route groups

| Base path | Responsibility |
| --- | --- |
| `/api/user` | Profiles, usernames, posts, comments, saves, access requests |
| `/api/recipes` | Recipe discovery, detail, comments, likes, CRUD operations |
| `/api/upload` | Authenticated Cloudinary image uploads |
| `/api/admin` | Dashboard, moderation, users, posts, access-request review |
| `/health` | Service health check |

## Data models

- `User`: Firebase UID, email, full name, unique username, and profile data.
- `Recipe`: author, title, slug, content, ingredients, steps, category, metadata, likes, and saves.
- `Comment`: comment author and recipe association.
- `UserAccess`: account status and re-entry/access-request state.

Mongoose creates indexes during startup. MongoDB usernames are enforced without case sensitivity.

## Security behavior

- CORS is limited to configured origins.
- Production rejects missing or wildcard CORS allowlists.
- Express JSON bodies are size limited.
- Uploads accept only validated JPEG, PNG, and WebP data.
- Unknown write fields are rejected.
- MongoDB operator keys are stripped from request bodies and queries.
- Public and authenticated route groups use token-bucket limits.
- Error responses include request IDs and omit internal diagnostic details.

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the API |
| `npm start` | Start the API for hosted execution |
| `npm run seed` | Seed recipes for the existing `ayushchoudhary8540` user |
| `npm test` | Run security and validation tests |
| `npm run check` | Check formatting |
| `npm run format` | Format backend files |

## Seed script

`seed.js` requires the MongoDB user `ayushchoudhary8540` to already exist. Create or update that user by signing in through the public frontend and changing the profile username, then run:

```powershell
npm run seed
```

The script updates or inserts sample recipes and assigns them to that user. It does not create Firebase or MongoDB accounts.

## Deployment

Set the service root to `backend/`, build with `npm ci`, and start with `npm start`.

Configure MongoDB, Cloudinary, Firebase project credentials, `ADMIN_EMAIL`, exact frontend CORS origins, and Firebase Admin secrets in the hosting provider. Set `NODE_ENV=production` and add `TRUST_PROXY` only when using a known reverse proxy.
