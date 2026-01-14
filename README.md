# 🎨 Collaborative Drawing App (Real-Time Whiteboard)

A real-time collaborative drawing application where users can **create or join rooms** and draw together on a shared canvas.  
Users can draw **rectangles, circles, freehand (pencil)**, use an **eraser**, change **stroke color** and **background color**, with **secure authentication**.

---

## 🚀 Features

### 🔐 Authentication
- Secure user **signup & login**
- JWT-based authentication
- Protected rooms (only authenticated users can join)

### 🏠 Room Management
- Create a drawing room with a unique Room ID
- Join an existing room using Room ID
- Multiple users can collaborate in the same room

### ✏️ Drawing Tools
- Pencil (freehand drawing)
- Rectangle
- Circle
- Eraser
- Stroke color picker
- Background color changer

### ⚡ Real-Time Collaboration
- Live drawing synchronization using **WebSockets**
- All users see updates instantly
- Low-latency communication

---

## 🛠 Tech Stack

### Frontend
- Next-js
- HTML5 Canvas
-  Tailwind 

### Backend
- Node.js
- Express.js
- WebSocket (ws)
- JWT Authentication

### Database
- PostgreSQL 
- Prisma ORM 

---

## 🧠 System Architecture

- REST APIs for authentication and room management
- WebSocket server for real-time drawing events
- Canvas rendering on client side
- Event-based drawing synchronization

---

🎯 Future Improvements

Undo / Redo support

Save canvas as image

Chat inside room

Role-based access (Admin / Viewer)

Drawing history persistence
