# Collaborative Drawing App

A real-time collaborative whiteboard application that enables multiple users to draw and collaborate on a shared canvas simultaneously.

Built using React and Socket.IO, the application synchronizes drawing actions across connected users in real time, creating a seamless collaborative experience.

## Live Demo

Application URL: https://collaborative-drawing-app-using-react.vercel.app/

## Overview

This project was developed to explore real-time communication systems and understand how collaborative applications synchronize user interactions across multiple clients.

The application provides a shared drawing environment where users can sketch, create diagrams, and collaborate instantly.

## Why I Built This

I wanted to gain practical experience with real-time systems and learn how modern collaborative applications work behind the scenes.

Through this project, I explored:

* Real-time client-server communication
* WebSocket-based event handling
* Interactive canvas rendering
* Full-stack application development
* Scalable application architecture

## Features

* Real-time collaborative drawing
* Multi-user synchronization
* Smooth freehand drawing experience
* Interactive canvas interface
* Responsive user experience
* Client-server architecture

## Tech Stack

### Frontend

* React.js
* Tailwind CSS
* Socket.IO Client
* Rough.js
* Perfect Freehand
* React Icons

### Backend

* Node.js
* Express.js
* Socket.IO
* CORS

## Project Structure

```text
Collaborative_Drawing_App/
│
├── client/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── server/
│   ├── index.js
│   └── package.json
│
└── README.md
```

## Getting Started

### Prerequisites

Make sure the following are installed:

* Node.js
* npm

### Clone the Repository

```bash
git clone https://github.com/Tammana17/Collaborative_Drawing_App_Using_React.git
```

### Start the Backend

```bash
cd server
npm install
npm start
```

Backend runs on:

```text
http://localhost:5000
```

### Start the Frontend

```bash
cd client
npm install
npm start
```

Frontend runs on:

```text
http://localhost:3000
```

## Concepts Explored

* WebSockets
* Real-Time Communication
* Event-Driven Architecture
* Canvas Rendering
* Client-Server Communication
* Interactive UI Design

## Future Improvements

* User authentication
* Private collaboration rooms
* Drawing history persistence
* Undo and redo functionality
* Additional drawing tools
* Export canvas as image
* Collaborative cursors


