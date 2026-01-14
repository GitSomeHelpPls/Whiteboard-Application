# 🎨 Whiteboard Application

A modern, collaborative whiteboard application built with React and real-time synchronization using WebSockets.

## ✨ Features

- **Real-time Collaboration** - Draw and collaborate with others in real-time
- **Multiple Tools** - Pen, eraser, shapes, text input, and more
- **Color Customization** - Choose from a palette of colors for your strokes
- **Canvas Management** - Create, save, and manage multiple canvases
- **Share & Collaborate** - Share canvases with other users via email
- **Authentication** - User login and registration system
- **Responsive Design** - Beautiful dark-themed UI with gradient accents

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm start
```

The app will open at [http://localhost:3000](http://localhost:3000)

## 📦 Available Scripts

### `npm start`
Runs the app in development mode with hot reload.

### `npm run build`
Builds the app for production to the `build` folder.

### `npm test`
Launches the test runner in interactive watch mode.

## 🏗️ Project Structure

```
src/
├── components/
│   ├── Board/          - Main canvas component
│   ├── Toolbar/        - Drawing tools toolbar
│   ├── Toolbox/        - Tool options panel
│   ├── Sidebar/        - Canvas management sidebar
│   ├── Login/          - Authentication
│   └── Register/       - User registration
├── store/
│   ├── BoardProvider   - Canvas state management
│   └── ToolboxProvider - Tools state management
├── utils/
│   ├── api.js          - API calls
│   ├── socket.js       - WebSocket connection
│   ├── element.js      - Drawing elements
│   └── math.js         - Math utilities
└── App.js              - Main app component
```

## 🔧 Tech Stack

- **Frontend**: React, Tailwind CSS
- **Real-time**: Socket.io
- **Drawing**: Canvas API, Rough.js
- **State Management**: React Context
- **Routing**: React Router

## � Author

Created by **Katherine**

## �📝 License

This project is open source and available under the MIT License.
