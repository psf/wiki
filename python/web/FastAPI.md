# FastAPI

[FastAPI](https://fastapi.tiangolo.com/) is a web framework for building HTTP APIs in Python from type hints. It is built on [Starlette](https://github.com/Kludex/starlette) for the web layer and [Pydantic](https://docs.pydantic.dev/) for data validation and serialization, and applications run on any ASGI server such as [Uvicorn](https://github.com/Kludex/uvicorn) or [Hypercorn](https://github.com/pgjones/hypercorn).

## How it works

Endpoints declare their inputs and outputs with ordinary annotations: path parameters, query parameters, request bodies and response models. FastAPI validates incoming data with Pydantic, converts the result to JSON, and generates an [OpenAPI](https://www.openapis.org/) schema from the same declarations. The schema is served at `/openapi.json`, with interactive documentation at `/docs` (Swagger UI) and `/redoc` (ReDoc).

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    price: float

@app.post("/items/")
async def create_item(item: Item) -> Item:
    return item
```

Save the code as `example.py` and run it with `fastapi dev example.py` (the FastAPI CLI) or `uvicorn example:app --reload`.

## Features

- Dependency injection with `Depends()`: share database sessions, configuration and authentication checks between endpoints, and override them in tests.
- Both `def` and `async def` handlers; synchronous handlers run in a threadpool.
- Security helpers in `fastapi.security`: OAuth2 password flow, bearer and JWT tokens, API keys, HTTP basic auth.
- WebSocket routes (`@app.websocket`) and background tasks.
- `TestClient`, built on HTTPX, for tests that call the application without starting a server.

## Ecosystem

- [Pydantic](https://docs.pydantic.dev/) and [pydantic-settings](https://github.com/pydantic/pydantic-settings) -- models and configuration
- [SQLModel](https://sqlmodel.tiangolo.com/), [SQLAlchemy](https://www.sqlalchemy.org/) and [Alembic](https://alembic.sqlalchemy.org/) -- database models and migrations
- [FastAPI Users](https://fastapi-users.github.io/fastapi-users/) -- registration, login and OAuth
- [Authlib](https://docs.authlib.org/) -- OAuth and OpenID Connect

## See also

- [WebFrameworks](WebFrameworks) -- the wider list of Python web frameworks
- [Django](Django), [Flask](Flask), [WSGIImplementations](WSGIImplementations)
- [Python for Artificial Intelligence](../science/PythonForArtificialIntelligence) -- AI and ML libraries, often exposed through FastAPI services
- [fastapi/fastapi](https://github.com/fastapi/fastapi) on GitHub and [fastapi](https://pypi.org/project/fastapi/) on PyPI
