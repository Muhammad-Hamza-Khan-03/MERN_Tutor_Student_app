# LearnBridge (MERN): Online Tutoring Platform with Real-time Chat, Session Booking and Role-based Dashboards

This repository is a MERN stack (MongoDB, Express, React, Node.js) tutoring platform where students find tutors, enrol in courses, book sessions and chat in real time. There are three roles (student, tutor, admin), each with its own dashboard. The API uses JWT authentication, Mongoose models with discriminators, Socket.IO for messaging and the usual Express security middleware. The React frontend uses Vite, Redux Toolkit and React Router.

It is a separate version of the [learn-bridge](https://github.com/Muhammad-Hamza-Khan-03/learn-bridge) project, with a different backend layout and a Redux-based frontend.

**Topics:** MERN stack, MongoDB, Mongoose, Express.js, Node.js, React 18, Vite, Redux Toolkit, React Router 6, Socket.IO, real-time chat, JWT authentication, role-based access control, REST API, helmet, express-rate-limit, express-mongo-sanitize, node-cache, WebRTC, Chart.js, Bootstrap, Tailwind CSS, edtech, tutoring platform.

## What it does

| Role | Features |
|---|---|
| Student | Browse and search tutors and courses, enrol and unenrol, book sessions, see upcoming and past sessions, review sessions, set learning goals |
| Tutor | Create and manage courses, set availability, offer sessions, add meeting links, search students |
| Admin | Manage users, view all sessions, platform statistics and reports (Chart.js) |
| Everyone | Register, log in, reset password, edit profile, one-to-one chat with typing indicators and unread counts |

## Architecture

```mermaid
flowchart LR
    B[React 18 + Vite<br/>Redux Toolkit slices] -->|Axios + JWT| API[Express API<br/>/api/v1]
    B <-->|Socket.IO<br/>JWT in handshake| IO[Socket.IO server]
    API --> MW[helmet, CORS, rate limit,<br/>mongo-sanitize, node-cache]
    MW --> R[Routes: auth, users, courses,<br/>sessions, messages, admin]
    R --> C[Controllers]
    C --> M[(MongoDB<br/>Mongoose)]
    IO --> M
```

### Data model

```mermaid
classDiagram
    User <|-- Student
    User <|-- Tutor
    User <|-- Admin
    Tutor "1" --> "*" Course : teaches
    Student "*" --> "*" Course : enrolled in
    Session --> Tutor
    Session --> Student
    Review --> Session
    Message --> User : sender / receiver
    Message --> Session : optional
```

`Student`, `Tutor` and `Admin` are Mongoose **discriminators** of `User` (`discriminatorKey: 'userType'`). All users live in one collection, but each role has its own fields, and one login route works for every role.

## API

All routes are under `/api/v1`.

| Group | Endpoints |
|---|---|
| `auth` | `POST /register`, `POST /login`, `POST /forgotpassword`, `PUT /resetpassword/:resettoken`, `GET /logout`, `GET /me`, `PUT /updatedetails`, `PUT /updatepassword` |
| `users` | `GET /`, `GET /:id`, `PUT /profile`, `GET /tutors/search`, `GET /tutors/:id`, `PUT /tutors/availability`, `PUT /students/learning-goals`, `GET /students/search` |
| `courses` | CRUD, `PUT /:id/enroll`, `PUT /:id/unenroll`, `GET /student/enrolled`, `GET /tutor/mycourses` |
| `sessions` | `POST /`, `GET /`, `GET /upcoming`, `GET /history`, `GET /:id`, `PUT /:id`, `PUT /:id/meeting-link` |
| `messages` | `GET /conversations`, `GET /unread`, `GET /session/:sessionId`, `GET /:userId`, `POST /`, `PUT /read/:userId` |
| `admin` | `GET/PUT/DELETE /users/:id`, `GET /users`, `GET /sessions`, `GET /stats`, `GET /reports` |

Socket events: `joinSession`, `leaveSession`, `privateMessage`, `typing`, `stopTyping` (client to server); `newMessage`, `sessionMessage`, `messageSent`, `userTyping`, `messageError` (server to client).

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 18, Vite 4, Redux Toolkit, React Router 6, Axios, Socket.IO client, Chart.js, Bootstrap 5, Tailwind CSS, date-fns |
| Backend | Node.js, Express 4, Mongoose 7, Socket.IO 4, jsonwebtoken, bcryptjs, validator |
| Security and performance | helmet, CORS, express-rate-limit (100 requests per 10 minutes), express-mongo-sanitize, node-cache |
| Database | MongoDB |

## Run locally

Requirements: Node.js 18 or later, MongoDB.

```bash
git clone https://github.com/Muhammad-Hamza-Khan-03/mern_tutor_student_app.git
cd mern_tutor_student_app/learn-bridge
npm install
```

Set `learn-bridge/.env` to your own values:

```bash
MONGODB_URI=mongodb://localhost:27017/learnbridge
PORT=5000
JWT_SECRET=a-long-random-string
NODE_ENV=development
```

```bash
npm run dev                      # API on http://localhost:5000
node src/seeds/seed.js           # optional sample data

cd ../my-frontend
npm install
npm run dev                      # http://localhost:5173
```

The frontend API address is set in `my-frontend/src/config/api.js`, and the backend only allows CORS from `http://localhost:5173`.

## Known issues

These bugs are easy to make in Express and Socket.IO apps, so the fixes are written out:

- **Cached responses can leak between users.** The cache middleware builds its key from `req.user?.id`, but it runs before the auth middleware sets `req.user`. Every user gets the key `guest`, so `/courses/tutor/mycourses` and `/sessions/upcoming` can return another user's data for up to 60 seconds. Fix: apply the cache after `protect` on the route itself, or include the user ID from the verified token in the key.
- **Every chat message is saved and sent twice.** `socket.on('privateMessage', ...)` is registered twice in `src/utils/socket.js`. Remove one handler.
- **Video calls do not connect.** `VideoRoom.jsx` sets up `RTCPeerConnection`, camera access and STUN servers, but the offer, answer and ICE candidates are not sent through Socket.IO yet, so the peers never meet. Fix: add `offer`, `answer` and `ice-candidate` relay events on the server.
- **Secrets are committed.** `.env` files are tracked in Git. Rotate those keys, remove the files from Git and add `.env` to `.gitignore`.
- The frontend `.env` uses the `REACT_APP_` prefix, which Vite ignores (Vite needs `VITE_`); URLs are hard-coded in `src/config/api.js` instead.
- No tests.

## Project layout

```text
learn-bridge/                  Express API
  server.js                    App, middleware, cache, route mounting, MongoDB connection
  src/routes/                  auth, users, courses, sessions, messages, admin
  src/controllers/             Route handlers
  src/models/                  User (+ Student, Tutor, Admin discriminators), Course, Session, Message, Review
  src/middleware/              JWT auth and role checks, error handler
  src/utils/socket.js          Socket.IO auth and chat events
  src/seeds/seed.js            Sample data
my-frontend/                   React + Vite app
  src/features/                Redux slices: auth, users, courses, sessions, chat, admin
  src/pages/                   student, tutor, admin, auth, shared (chat, video)
  src/components/routing/      PrivateRoute, RoleRoute
```

## What this project shows

- Full-stack JavaScript development with the MERN stack.
- REST API design with Express, JWT authentication and role-based access control.
- Real-time features with Socket.IO: authenticated sockets, rooms, typing indicators.
- MongoDB data modelling with Mongoose discriminators.
- State management with Redux Toolkit and protected routes with React Router.

## Author

Muhammad Hamza Khan, Full-Stack AI Engineer, Lahore, Pakistan · [Portfolio](https://muhammadhamzakhan.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/muhammadhamzakhan/) · [GitHub](https://github.com/Muhammad-Hamza-Khan-03)
