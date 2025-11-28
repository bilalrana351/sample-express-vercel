# Express TypeScript Backend

A modern Express.js backend built with TypeScript.

## Features

- ✨ TypeScript for type safety
- 🚀 Express.js for robust API development
- 🔄 Hot reload with ts-node-dev
- 🛡️ CORS enabled
- 📝 ESLint for code quality
- 🌍 Environment variables with dotenv

## Prerequisites

- Node.js (v16 or higher)
- npm or yarn

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Set up environment variables

Create a `.env` file in the root directory:

```env
PORT=3000
NODE_ENV=development
```

### 3. Run the development server

```bash
npm run dev
```

The server will start on `http://localhost:3000`

## Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build the project for production
- `npm start` - Run the production build
- `npm run lint` - Run ESLint

## API Endpoints

### GET /
Returns a welcome message

**Response:**
```json
{
  "message": "Welcome to Express TypeScript API",
  "timestamp": "2025-11-28T..."
}
```

### GET /health
Health check endpoint

**Response:**
```json
{
  "status": "OK",
  "uptime": 123.45
}
```

## Project Structure

```
ExpressSample/
├── src/
│   └── index.ts          # Main application file
├── dist/                 # Compiled JavaScript (generated)
├── .env                  # Environment variables (create this)
├── .gitignore           # Git ignore rules
├── package.json         # Project dependencies
├── tsconfig.json        # TypeScript configuration
└── README.md           # This file
```

## License

ISC

