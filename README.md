# 💬 PulseChat – Real-Time Messaging Application

A full-stack real-time chat application built using the MERN stack and Socket.IO, enabling users to communicate seamlessly through private conversations and group chats.

🔗 **Live Demo:** https://pulse-chat-pe43.vercel.app/

---

## 📌 Overview

PulseChat is a modern real-time messaging platform designed to provide seamless communication between users.

Built with React, Node.js, Express.js, MongoDB, and Socket.IO, it supports instant messaging, group conversations, online presence tracking, and real-time message updates.

The application focuses on real-time communication, secure authentication, efficient state management, and a responsive user interface.

## ✨ Key Features

- 🔐 **User Authentication:** Secure JWT-based authentication.
- 💬 **Real-Time Messaging:** Instant communication using Socket.IO.
- 👥 **Group Chats:** Create and participate in group conversations.
- 🟢 **Online Status:** Track users' online presence.
- ⌨️ **Typing Indicators:** See when another user is typing.
- 🔔 **Message Notifications:** Track unread messages.
- ✔️ **Message Receipts:** Track message delivery/read status.
- ☁️ **Cloudinary Integration:** Manage media uploads.
- 📱 **Responsive UI:** Seamless experience across different devices.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Styling | Tailwind CSS, shadcn/ui |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Real-Time Communication | Socket.IO |
| Authentication | JWT |
| Media Storage | Cloudinary |
| Notifications | React Hot Toast / Sonner |
| Deployment | Vercel, Render |

## 🏗️ Architecture

PulseChat follows a client-server architecture.

```text
          React Frontend
                |
                |
          Axios / Socket.IO
                |
                |
        Node.js + Express
                |
         ----------------
         |              |
      MongoDB        Socket.IO
         |              |
      Database     Real-Time Events
```

## 📂 ## 📂 Project Structure

```text
PulseChat/
│
├── backend/
│   ├── config/              # Database and service configurations
│   ├── controllers/         # Request handling and business logic
│   ├── middlewares/         # Authentication and custom middleware
│   ├── models/              # MongoDB/Mongoose schemas
│   ├── routes/              # API route definitions
│   ├── utils/               # Helper functions and utilities
│   ├── .env                 # Backend environment variables
│   ├── .gitignore
│   ├── index.js             # Backend entry point
│   ├── package.json
│   └── package-lock.json
│
├── frontend/
│   ├── src/                 # React application source code
│   ├── .env                 # Frontend environment variables
│   ├── .gitignore
│   ├── components.json      # UI component configuration
│   ├── eslint.config.js
│   ├── index.html
│   ├── jsconfig.json
│   ├── package.json
│   ├── package-lock.json
│   ├── vercel.json          # Vercel deployment configuration
│   └── vite.config.js       # Vite configuration
│
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/priyanshukumar55a-cmyk/PulseChat.git

cd PulseChat
```

### 2. Install Dependencies

Install frontend dependencies:

```bash
cd frontend
npm install
```

Install backend dependencies:

```bash
cd ../backend
npm install
```

### 3. 🔐 Configure Environment Variables

To run PulseChat locally, configure the following environment variables.

### Backend Configuration

Create a `.env` file inside the `backend` directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret

CLIENT_URL=http://localhost:5173

EMAIL=your_email_address
EMAIL_PASS=your_email_app_password
```

### Frontend Configuration

Create a `.env` file inside the `frontend` directory:

```env
VITE_API_URL=http://localhost:5000
VITE_SOCKET_URL=http://localhost:5000
```

**Note:**
- Replace placeholder values with your actual configuration.
- Use your MongoDB connection string and Cloudinary credentials.
- Configure `EMAIL_PASS` using your email provider's app password.
- Update `CLIENT_URL` according to your frontend URL.
- Update `VITE_API_URL` and `VITE_SOCKET_URL` according to your backend deployment URL.
- Never commit `.env` files or expose sensitive credentials publicly.

Never expose secret credentials in your repository.

### 4. Run the Application

Start the backend:

```bash
cd backend
npm start
```

Start the frontend in another terminal:

```bash
cd frontend
npm run dev
```

Open the local development URL provided by Vite.

## 📸 Screenshots

<img width="1917" height="970" alt="Screenshot 2026-12-12 002152" src="https://github.com/user-attachments/assets/260d5748-ebfb-4ccd-b161-6e9d4ee3f96e" />
<img width="1917" height="972" alt="Screenshot 2026-12-12 002217" src="https://github.com/user-attachments/assets/96427d99-92a4-4d0c-a492-f70dda00fa53" />
<img width="1917" height="971" alt="Screenshot 2026-12-12 002438" src="https://github.com/user-attachments/assets/6cd1163a-ccc2-42f1-92e4-8ab4dbbbe0a9" />
<img width="1917" height="971" alt="Screenshot 2026-12-12 003324" src="https://github.com/user-attachments/assets/d5f45603-e847-4745-bae7-0387ac2855ed" />
<img width="1917" height="976" alt="Screenshot 2026-12-12 003609" src="https://github.com/user-attachments/assets/d6807661-4ca6-433b-993b-f9281d45353f" />


## 🚀 Future Improvements

- Google Authentication.
- Media and file sharing.
- Enhanced notification system.
- Improved chat experience and user interactions.

## 👨‍💻 Developer

**Priyanshu Kumar Agarwal**

B.Tech CSE | IIIT Ranchi

GitHub: https://github.com/priyanshukumar55a-cmyk

---

⭐ If you like this project, consider giving it a star!
