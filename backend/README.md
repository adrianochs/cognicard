# CogniCard Backend

FastAPI-based backend for the CogniCard application.

## Setup

1. **Activate virtual environment:**

   ```bash
   source venv/bin/activate
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Development

### Running the server

```bash
# Development mode with auto-reload
uvicorn main:app --reload --host 0.0.0.0 --port 8000

# Or run directly
python main.py
```

### Code Quality Tools

- **Black** - Code formatting

  ```bash
  black .
  ```

- **Ruff** - Linting and import sorting

  ```bash
  ruff check .
  ruff format .
  ```

- **MyPy** - Type checking
  ```bash
  mypy .
  ```

### Testing

```bash
pytest
```

## API Documentation

Once the server is running, visit:

- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc
- **Health Check**: http://localhost:8000/health
