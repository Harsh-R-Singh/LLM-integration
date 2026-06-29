# API For Your LLM

This is a simple API for your LLM (Large Language Model) that uses FastAPI and Ollama.

## Prerequisites

- Python 3.10+
- Ollama installed and running

## Installation

```bash
pip install -r requirements.txt
```

## Usage

```bash
uvicorn main:app --reload
```

## API Reference

### Generate

**POST /generate**

Generate text based on the given prompt.

**Request:**

```http
POST /generate
Content-Type: application/json

{
  "prompt": "Hello, how are you?"
}
```

**Response:**

```http
200 OK
Content-Type: application/json

{
  "response": "I'm fine, thank you!"
}
```