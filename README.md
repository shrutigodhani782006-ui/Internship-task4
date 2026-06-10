# Simple Login Authentication System

A simple full-stack login authentication system built with Node.js, Express, and local JSON storage.

## Features
- **Registration**: Users can create an account with a username and password (hashed with bcrypt).
- **Login**: Authenticate users using JWT (JSON Web Tokens) stored in cookies.
- **Secured Page**: A page that's only accessible to authenticated users.
- **Logout**: Securely clear the authentication token.

## Tech Stack
- **Backend**: Node.js, Express
- **Authentication**: JWT, bcryptjs
- **Frontend**: HTML5, CSS3, Vanilla JavaScript

## Getting Started

### Prerequisites
- Node.js installed on your machine.

### Installation
1. Install dependencies:
   ```bash
   npm install
   ```

2. Create a `.env` file (already created for you):
   ```env
   SECRET_KEY=your_secret_key
   PORT=3000
   ```

### Running the Project
Start the server in development mode:
```bash
npm run dev
```
The application will be available at `http://localhost:3000`.

## Project Structure
- `server.js`: Express server with auth logic.
- `public/`: Frontend assets (HTML, CSS, JS).
- `users.json`: Local storage for user data.
- `.env`: Environment variables.
