# FB Social

A full-stack social media application with a React frontend and an Express/MongoDB backend. It brings together profiles, posts, stories, friends, messaging, notifications, and real-time updates.

## Features

- **Authentication:** Register, log in, refresh tokens, log out, and access protected routes.
- **Profiles:** Edit your name and bio; upload or change your profile and cover photos with an image preview.
- **Feed:** Create text or image posts, like and unlike posts, comment, and delete your own posts.
- **Stories:** Share image or video stories that expire after 24 hours.
- **Friends:** Send, accept, reject, and remove friend requests; view friend suggestions.
- **Messaging:** Send one-to-one text messages and attachments, with typing indicators, seen receipts, and online presence.
- **Notifications:** Receive activity notifications, track unread counts, and mark notifications as read.
- **Real-time updates:** Use Socket.IO for messaging, presence, and in-app notification updates.

## Technology

| Area | Technologies |
|---|---|
| Frontend | React 19, Redux Toolkit, React Router, Axios, Vite, Tailwind CSS |
| Backend | Node.js, Express, MongoDB, Mongoose, JWT, Socket.IO, Multer |
| Media storage | Cloudinary |

## Project structure

```text
FB/
├── Backend/       # Express API, Socket.IO server, and MongoDB models
└── Frontend/      # React application, Redux store, pages, and components
```

## Requirements

Install the following before starting:

- Node.js and npm
- A reachable MongoDB database
- Cloudinary credentials for media uploads

## Local setup

### 1. Configure the backend

Create `Backend/.env`:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/fb-social
JWT_ACCESS_SECRET=replace-with-a-long-random-secret
JWT_REFRESH_SECRET=replace-with-a-different-long-random-secret
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
CLIENT_ORIGIN=http://localhost:5173
```

Use your actual MongoDB connection string and Cloudinary credentials. Never commit real secrets to Git.

### 2. Configure the frontend

Create `Frontend/.env` using `Frontend/.env.example` as a guide:

```env
VITE_API_BASE_URL=http://localhost:5000/api
VITE_SOCKET_URL=http://localhost:5000
```

### 3. Install dependencies

Run these commands from the repository root:

```bash
cd Backend
npm install
cd ../Frontend
npm install
```

### 4. Start the application

Start the backend in one terminal:

```bash
cd Backend
npm run dev
```

Start the frontend in another terminal:

```bash
cd Frontend
npm run dev
```

The backend defaults to `http://localhost:5000`; Vite usually serves the frontend at `http://localhost:5173`.

## API overview

Base URL: `http://localhost:5000/api`

### Health

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Check API availability |

### Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/auth/register` | Register an account |
| `POST` | `/auth/login` | Sign in |
| `POST` | `/auth/refresh` | Refresh the session |
| `POST` | `/auth/logout` | Sign out and revoke the refresh-token lineage |
| `GET` | `/auth/me` | Get the current user |

### Users, profiles, and friends

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/users` | List users |
| `GET` | `/users/profile` | Get the current profile |
| `PUT` | `/users/profile` | Update profile fields and/or upload `avatar` and `coverPhoto` |
| `GET` | `/users/friends` | List friends |
| `POST` | `/users/friends/request/:userId` | Send a friend request |
| `POST` | `/users/friends/request/:userId/accept` | Accept a friend request |
| `POST` | `/users/friends/request/:userId/reject` | Reject a friend request |
| `DELETE` | `/users/friends/:userId` | Remove a friend |

### Posts and stories

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/posts` | Get the feed |
| `POST` | `/posts` | Create a post; optional multipart field `media[]` |
| `POST` | `/posts/:postId/like` | Like or unlike a post |
| `POST` | `/posts/:postId/comments` | Add a comment |
| `DELETE` | `/posts/:postId` | Delete your own post |
| `GET` | `/stories` | Get stories |
| `GET` | `/stories/friends` | Get friends’ stories |
| `POST` | `/stories` | Create a story; multipart field `media` |

### Messages and conversations

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/messages/unread/count` | Get the unread message count |
| `GET` | `/messages/:userId` | Get messages with a user |
| `POST` | `/messages/:userId` | Send a message; optional chat attachment |
| `PATCH` | `/messages/:messageId/seen` | Mark a message as seen |
| `GET` | `/conversations` | List conversations |

### Notifications

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/notifications` | List notifications |
| `GET` | `/notifications/unread/count` | Get the unread notification count |
| `PATCH` | `/notifications/read-all` | Mark all notifications as read |

Unless an endpoint is explicitly public, API routes require a valid access token.

## Real-time events

The client and server communicate over Socket.IO.

### Client emits

| Event | Data |
|---|---|
| `conversation:join` | `{ userId }` |
| `typing` | `{ receiverId }` |
| `stop-typing` | `{ receiverId }` |
| `message:send` | `{ receiverId, text, attachment? }` |
| `message:seen` | `{ messageId }` |

### Server emits

| Event | Data |
|---|---|
| `users:online` | `User[]` |
| `typing` | `{ userId }` |
| `stop-typing` | `{ userId }` |
| `message:new` | `{ message }` |
| `message:seen` | `{ messageId, seen, by }` |
| `notification:new` | Notification |

The frontend app shell listens for new notifications to update the unread badge and show a dismissible toast. The notifications page refreshes when new activity arrives.

## Authentication flow

1. The frontend submits a registration or login request.
2. The backend returns access and refresh tokens with user data.
3. The frontend stores the session through its `authStorage` module.
4. The shared API client sends the access token as a Bearer token.
5. When an access token expires, the client calls `/auth/refresh` and retries the original request.
6. Logout revokes the refresh-token lineage by incrementing the user’s `tokenVersion`.

Review the token storage approach and XSS protections before deploying the application publicly.

## Media upload limits

| Upload | Accepted media | Limit |
|---|---|---|
| Profile avatar and cover photo | Images | 5 MB each |
| Post media | Images | 5 MB each, up to 5 files |
| Story media | Images or video | 20 MB |
| Chat attachment | As accepted by the backend | 25 MB |

The backend uses Multer for uploads and Cloudinary for media storage. Confirm the server’s validation rules before changing these limits.

## Data model overview

- **User:** Authentication fields, profile details, avatar and cover URLs, friends, and friend-request state.
- **Post:** Author, content, media URLs, likes, and comments.
- **Story:** Author, media URL, and expiration time; stories expire after 24 hours using a MongoDB TTL index.
- **Conversation:** Members and last-message information.
- **Message:** Sender, receiver, text or media attachment, and seen status.
- **Notification:** Recipient, sender, event type, optional post reference, and read status.

## Build and production

Frontend:

```bash
cd Frontend
npm run build
npm run preview
```

Backend:

```bash
cd Backend
npm start
```

## Troubleshooting

- **401 Unauthorized:** Check that the backend secrets are configured and the session is still valid.
- **Media upload fails:** Check Cloudinary credentials, file type, and size limits.
- **Socket.IO does not connect:** Check `VITE_SOCKET_URL`, `CLIENT_ORIGIN`, and that the backend server is running.
- **No real-time notifications:** Confirm that the user is signed in, the app shell is loaded, and the socket connection is active.

## Security notes

- Never commit `.env` files, JWT secrets, or Cloudinary credentials.
- Rotate credentials immediately if they are exposed.
- Restrict CORS origins in production.
- Use HTTPS and secure production cookie/server settings.
- Keep protected routes behind authentication middleware.
- Validate uploaded files and enforce size limits on the server.
- Do not expose tokens or private user data in logs or API responses.

## Future improvements

- Add automated unit, integration, and end-to-end tests.
- Add or strengthen request validation.
- Add pagination for posts, messages, and notifications.
- Review token storage and production session protections.
- Add Docker and CI/CD workflows.

## License

No license is currently specified. Add a license before allowing others to reuse or distribute this project.
