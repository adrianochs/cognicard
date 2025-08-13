# CogniCard

A full-stack application built with Next.js frontend and FastAPI backend, featuring
professional-grade development tooling.

## 🏗️ Project Structure

```
cognicard/
├── frontend/          # Next.js application
├── backend/           # FastAPI application
├── package.json       # Root package.json with workspace scripts
└── README.md         # This file
```

## 🚀 Quick Start

### Prerequisites

- **Node.js** >= 18.0.0
- **npm** >= 9.0.0
- **Python** >= 3.10
- **Git**

### Installation

1. **Clone the repository:**

   ```bash
   git clone <repository-url>
   cd cognicard
   ```

2. **Install frontend dependencies:**

   ```bash
   cd frontend
   npm install
   cd ..
   ```

3. **Set up backend environment:**

   ```bash
   cd backend
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   cd ..
   ```

4. **Install root dependencies:**
   ```bash
   npm install
   ```

## 🛠️ Development

### Running Both Services

```bash
# Start both frontend and backend in development mode
npm run dev
```

This will start:

- **Frontend**: http://localhost:3000
- **Backend**: http://localhost:8000

### Running Services Individually

```bash
# Frontend only
npm run dev:frontend

# Backend only
npm run dev:backend
```

## 🧹 Code Quality

### Frontend (Next.js)

- **ESLint**: Code linting with Next.js and TypeScript rules
- **Prettier**: Code formatting
- **TypeScript**: Static type checking

```bash
npm run lint:frontend      # Run ESLint
npm run format:frontend    # Format with Prettier
npm run type-check:frontend # TypeScript check
```

### Backend (FastAPI)

- **Ruff**: Fast Python linter and formatter
- **Black**: Code formatting
- **MyPy**: Static type checking
- **Pytest**: Testing framework

```bash
npm run lint:backend       # Run Ruff
npm run format:backend     # Format with Black
npm run type-check:backend # MyPy type checking
npm run test:backend       # Run tests
```

### All Projects

```bash
npm run lint        # Lint both projects
npm run format      # Format both projects
npm run type-check  # Type check both projects
npm run test        # Test both projects
```

## 📚 API Documentation

Once the backend is running, visit:

- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc
- **Health Check**: http://localhost:8000/health

## 🏃‍♂️ Available Scripts

| Script               | Description                                         |
| -------------------- | --------------------------------------------------- |
| `npm run dev`        | Start both frontend and backend in development mode |
| `npm run build`      | Build the frontend for production                   |
| `npm run start`      | Start the frontend in production mode               |
| `npm run lint`       | Run linting on both projects                        |
| `npm run format`     | Format code in both projects                        |
| `npm run type-check` | Run type checking on both projects                  |
| `npm run test`       | Run tests on both projects                          |

## 🛠️ Tech Stack

### Frontend

- **Next.js 14** - React framework
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first CSS framework
- **ESLint** - Code linting
- **Prettier** - Code formatting

### Backend

- **FastAPI** - Modern Python web framework
- **Uvicorn** - ASGI server
- **Pydantic** - Data validation
- **Ruff** - Fast Python linter
- **Black** - Code formatter
- **MyPy** - Static type checker
- **Pytest** - Testing framework

## 📁 Project Structure Details

### Frontend (`/frontend`)

- Next.js App Router
- TypeScript configuration
- Tailwind CSS setup
- ESLint + Prettier integration
- Component-based architecture

### Backend (`/backend`)

- FastAPI application structure
- Virtual environment setup
- Code quality tools configuration
- API endpoints with CORS support
- Testing setup with pytest

## 🤝 Contributing

1. Ensure code quality tools pass:

   ```bash
   npm run lint
   npm run format
   npm run type-check
   npm run test
   ```

2. Follow the established code style:
   - Frontend: ESLint + Prettier rules
   - Backend: Black + Ruff + MyPy rules

## 📝 License

This project is private and proprietary.
