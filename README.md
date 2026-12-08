# Tourism Management System

A full-stack tourism platform for discovering destinations, managing accommodation and transportation, creating tour packages, and handling bookings from a mobile-friendly application.

## Project overview

This repository contains:

- A cross-platform mobile/web client built with Expo, React Native, TypeScript, and Expo Router.
- A REST API built with Node.js, Express, and MongoDB.
- Customer workflows for registration, login, exploring hotels and transport, booking trips, viewing receipts, and leaving feedback.
- Admin workflows for managing users, hotels, transportation, tour packages, bookings, and feedback.

## Highlights

- File-based navigation with Expo Router.
- JWT-based user authentication with password hashing using bcrypt.
- MongoDB data models for users, hotels, transportation, tour packages, bookings, and feedback.
- RESTful CRUD endpoints for the core travel-management resources.
- Image upload support through Multer and static upload serving.
- Responsive layouts for Android, iOS, and web.
- API endpoint reference in [`API_ENDPOINT_TABLE.md`](./API_ENDPOINT_TABLE.md).

## Technology stack

| Area | Technologies |
| --- | --- |
| Client | React Native, Expo, TypeScript, Expo Router |
| Navigation and UI | React Navigation, React Native Safe Area Context, React Native Reanimated |
| Server | Node.js, Express 5 |
| Database | MongoDB with Mongoose |
| Authentication | JSON Web Tokens, bcryptjs, AsyncStorage |
| Supporting services | Nodemailer, Multer, CORS, dotenv |

## Repository structure

```text
.
├── Backend/
│   └── src/
│       ├── config/          # Database configuration
│       ├── controllers/     # Request handlers
│       ├── middleware/      # Authentication and request middleware
│       ├── models/          # Mongoose schemas
│       ├── routes/          # REST API routes
│       └── utils/           # Shared server utilities
├── Tourism_Managment_System/
│   ├── app/                 # Expo Router screens and admin screens
│   └── src/                 # Client configuration and shared logic
└── API_ENDPOINT_TABLE.md    # API endpoint reference
```

## Getting started

### Prerequisites

- Node.js 18 or later
- npm
- MongoDB database
- Expo CLI or the Expo Go mobile app (optional, for device testing)

### 1. Configure the backend

```bash
cd Backend
npm install
```

Create `Backend/.env` with your own local values. Never commit credentials:

```env
MONGO_URI=mongodb://127.0.0.1:27017/tourism-management
PORT=5000
JWT_SECRET=replace-with-a-long-random-secret
NODE_ENV=development
EMAIL_SERVICE=
EMAIL_USER=
EMAIL_PASSWORD=
```

Start the API:

```bash
npm run dev
```

The API runs at `http://localhost:5000`. Check `GET /api/status` to verify that it is available.

### 2. Run the client

In a second terminal:

```bash
cd Tourism_Managment_System
npm install
npm start
```

Expo provides shortcuts for common targets:

```bash
npm run android
npm run ios
npm run web
```

For a physical device, configure the client to use an API address reachable from that device. The client already supports web localhost, Android emulator, LAN, and the configured production API fallback through [`src/config.ts`](./Tourism_Managment_System/src/config.ts).

## Useful commands

### Backend

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the API with Nodemon |
| `npm start` | Start the API with Node |

### Client

| Command | Purpose |
| --- | --- |
| `npm start` | Start the Expo development server |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Run the TypeScript compiler without emitting files |
| `npm run web` | Start the web version |

## API modules

The backend exposes modules for:

- Authentication and user management
- Hotels and accommodation
- Transportation
- Bookings and booking status
- Tour packages
- Feedback
- Health/status checks

See the complete request and response reference in [`API_ENDPOINT_TABLE.md`](./API_ENDPOINT_TABLE.md).

## Engineering notes

- Environment variables and credentials are intentionally kept outside source control.
- The client and API are separated into independently installable applications.
- The API uses centralized error handling and reusable controllers, models, routes, and utilities.
- The project is structured to support future additions such as payment integration, stronger role-based authorization, and automated tests.

## Author

Built as a full-stack tourism-management project demonstrating mobile application development, REST API design, MongoDB persistence, authentication, and admin-oriented business workflows.

## Screenshots

| Home | Login | Tour Packages |
|------|-------|---------------|
| <img src="screenshots/Home.jpeg" width="250"> | <img src="screenshots/Login.jpeg" width="250"> | <img src="screenshots/TourPackages.jpeg" width="250"> |

| Accommodation | Accommodation Details | Transportation |
|---------------|-----------------------|----------------|
| <img src="screenshots/Accomodation.jpeg" width="250"> | <img src="screenshots/Accomodation%20Details.jpeg" width="250"> | <img src="screenshots/Transportation.jpeg" width="250"> |

| Booking | Admin |
|---------|-------|
| <img src="screenshots/Booking.jpeg" width="250"> | <img src="screenshots/Admin.jpeg" width="250"> |
