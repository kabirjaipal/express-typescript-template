# Express + TypeScript Production Template

Production-grade, lightweight Express + TypeScript backend template repository designed for modern web applications and APIs.

## Features

- **TypeScript-first** - Strongly typed with strict TypeScript configuration
- **Security** - Helmet, CORS, and rate limiting
- **Logging** - Pino structured logging with request correlation IDs
- **Error Handling** - Centralized error handling middleware with typed API responses
- **DevOps** - Multi-stage Dockerfile and GitHub Actions CI/CD

## Quick Start

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Set up environment:**
   ```bash
   cp .env.example .env
   ```

3. **Run development server:**
   ```bash
   npm run dev
   ```

## Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint with auto-fix
- `npm run format` - Format code with Prettier

## License

MIT