# Team Chat Application

A real-time team chat application built with React, Node.js, Express, MongoDB, and Socket.IO. Features include authentication, channels, direct messages, file uploads, and emoji support.

## Tech Stack

### Frontend
- **React 19** with Vite
- **Tailwind CSS** for styling
- **Socket.IO Client** for real-time communication
- **React Router** for navigation
- **Axios** for API requests
- **Emoji Picker React** for emoji support
- **Lucide React / React Icons** for icons

### Backend
- **Node.js** with Express 5
- **MongoDB** with Mongoose
- **Socket.IO** for real-time messaging
- **JWT** for authentication
- **bcrypt/bcryptjs** for password hashing
- **Multer** for file uploads
- **Nodemailer** for emails
- **Twilio** for SMS
- **Cookie Parser** for cookie handling

## Project Structure

```
Team-Chat-Application/
├── backend/
│   ├── index.js                 # Entry point
│   ├── package.json
│   └── src/
│       ├── controllers/         # Route controllers
│       ├── db/                  # Database connection
│       ├── middleware/          # Auth & upload middleware
│       ├── models/              # Mongoose models
│       ├── routes/              # API routes
│       ├── sockets/             # Socket.IO handlers
│       └── utils/               # Helper utilities
└── frontend/
    ├── package.json
    ├── vite.config.js
    └── src/
        ├── components/          # React components
        ├── pages/               # Page components
        ├── auth/                # Auth pages
        ├── hooks/               # Custom hooks
        ├── context/             # React context
        └── utils/               # Utility functions
```

## Features

- **User Authentication**: Sign up, sign in, logout, password update
- **Real-time Messaging**: Socket.IO powered instant messaging
- **Channels**: Create and join team channels
- **Direct Messages**: Private messaging between users
- **Friend Requests**: Send/accept friend requests
- **File Uploads**: Profile picture uploads with Multer
- **Emoji Support**: Emoji picker in messages
- **Responsive UI**: Tailwind CSS for modern styling

## Getting Started

### Prerequisites
- Node.js 18+
- MongoDB instance (local or Atlas)
- npm or yarn

### Environment Variables

Create `.env` files in both `backend/` and `frontend/` directories.

**Backend (.env):**
```env
PORT=3002
MONGODB_URI=mongodb://localhost:27017/teamchat
JWT_SECRET=your-secret-key
CLIENT_URL=http://localhost:5173
# Email/SMS config (optional)
EMAIL_USER=
EMAIL_PASS=
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=
```

**Frontend (.env):**
```env
VITE_API_URL=http://localhost:3002
VITE_SOCKET_URL=http://localhost:3002
```

### Installation

**Backend:**
```bash
cd backend
npm install
npm run dev
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

The frontend will run on `http://localhost:5173` and backend on `http://localhost:3002`.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/signup` | Register new user |
| POST | `/api/auth/login` | User login |
| POST | `/api/auth/logout` | User logout |
| PUT | `/api/auth/update-password` | Update password |
| GET | `/api/channels` | Get all channels |
| POST | `/api/channels` | Create channel |
| GET | `/api/channels/:id/messages` | Get channel messages |
| POST | `/api/messages` | Send message |
| GET | `/api/private-requests` | Get friend requests |
| POST | `/api/private-requests` | Send friend request |

## Socket Events

### Client → Server
- `join_channel` - Join a channel room
- `leave_channel` - Leave a channel room
- `send_message` - Send a message
- `private_message` - Send direct message
- `typing` - Typing indicator

### Server → Client
- `new_message` - New message received
- `user_joined` - User joined channel
- `user_left` - User left channel
- `private_message` - Direct message received
- `friend_request` - New friend request
- `request_accepted` - Friend request accepted

## Scripts

**Backend:**
- `npm start` - Start production server
- `npm run dev` - Start with nodemon

**Frontend:**
- `npm run dev` - Start Vite dev server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Deployment

### Backend
Deploy to any Node.js hosting (Render, Railway, Heroku, etc.):
1. Set environment variables
2. Ensure MongoDB is accessible
3. Run `npm start`

### Frontend
Deploy to Vercel, Netlify, or any static hosting:
1. Set `VITE_API_URL` and `VITE_SOCKET_URL` to production backend URL
2. Run `npm run build`
3. Deploy `dist/` folder

## License

ISC
