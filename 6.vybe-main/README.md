VYBE

A full-stack social media platform built from scratch — React.js + Node.js + Express.js + MongoDB — with real-time features powered by Socket.IO, media storage via Cloudinary, and secure authentication using JWT. Designed for high performance, responsiveness, and instant user synchronization.

🚀 Features

Reels (video upload, playback, Cloudinary-backed storage, looping)

Stories with auto-expiry

Real-time chat (Socket.IO) with typing indicators and presence

Live notifications for likes, comments, follows, and messages

Create / edit / delete posts, likes, comments

JWT-based authentication & role-safe endpoints

Responsive UI built with Tailwind CSS

Deployed on Render

🧰 Tech Stack

React.js, Node.js, Express.js, MongoDB, Tailwind CSS, Socket.IO, Cloudinary, JWT Authentication, Render Cloud

1. Clone
https://github.com/ShaktiCodes/6.vybe.git
cd 6.vybe

2. Install
# install server deps
cd server
npm install

# install client deps
cd ../client
npm install

server/.env

PORT=8000
MONGO_URI=<your_mongo_connection_string>
JWT_SECRET=<strong_jwt_secret>
CLOUDINARY_CLOUD_NAME=<cloud_name>
CLOUDINARY_API_KEY=<api_key>
CLOUDINARY_API_SECRET=<api_secret>
FRONTEND_URL=http://localhost:3000


client/.env

VITE_API_BASE_URL=http://localhost:5000/api
VITE_SOCKET_URL=http://localhost:5000

4. Start (development)

Open two terminals:

Server

cd server
npm run dev      # or `nodemon index.js`


Client

cd client
npm run dev      # Vite or CRA script

⚙️ Important Scripts

Server

npm run dev — start server in dev (nodemon)

npm start — start server in production

Client

npm run dev — start frontend dev server

npm run build — build production bundle

npm run preview — preview production build (if using Vite)

🔐 Auth & Security

JWT used for stateless authentication (access tokens)

Protected routes on the server using middleware

Input validation and sanitization recommended (e.g., Joi or express-validator)

Rate limiting and helmet recommended for production

📡 Real-time (Socket.IO)

Socket server integrated into Express (or separate Socket server)

Events implemented: connect, disconnect, typing, message, notification

Rooms/Namespaces used for private chats and groups

Reconnection and offline message handling on client

📸 Media Uploads (Cloudinary)

Client uploads media to Cloudinary via signed server URLs or direct upload with secure API keys (recommended: server-side upload or signed uploads)

Store returned Cloudinary URLs/IDs in MongoDB for posts, reels, and stories

Use Cloudinary transformations for optimized delivery

🧩 Database Design (high-level)

Users — profile, hashed password, avatar, followers/following

Posts — media, caption, author, likes, comments, timestamps

Stories — media, author, expiresAt

Messages — from, to, content, timestamp, status (delivered/read)

Notifications — type, actor, target, readStatus

📦 Deployment Notes (Render)

Push repository to GitHub.

Create two Render services:

Web Service for server (Node environment), set PORT and environment variables.

Static/Node service for client build or use Render static site (build command: npm run build in /client).

Configure CORS and FRONTEND_URL / VITE_API_BASE_URL.

Set up persistent MongoDB (Atlas) and Cloudinary via environment variables in Render.

Ensure WebSocket support: use Render’s WebSocket-capable service or host sockets on a separate WebSocket provider if needed.

✅ Performance & Metrics (example claims)

~98% real-time communication accuracy (Socket.IO)

~97% optimized media upload success (Cloudinary integration)

~95% secure authentication success rate (JWT + server-side checks)

~99% responsive UI across devices (Tailwind CSS + responsive design)

(Adjust metrics as appropriate to your measured results.)

🤝 Contributing

Contributions are welcome. Please:

Fork the repo

Create a feature branch (feature/awesome)

Commit changes with clear messages

Open a Pull Request describing your change

