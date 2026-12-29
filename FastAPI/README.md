# FastAPI Learning Curriculum — Zero to Production

A complete, progressive, beginner-to-advanced **FastAPI** learning resource built exclusively with Jupyter Notebooks (`.ipynb`) — authored and maintained by **Mukunda**.

Designed for Python learners who have **never built a backend application before**, this curriculum walks one concept at a time from HTTP fundamentals and your first `app = FastAPI()` route all the way through **Pydantic v2**, **Swagger UI**, **Postman**, **SQLAlchemy 2.x**, **JWT/RBAC security**, **WebSockets**, **layered architecture**, **testing**, **Docker deployment**, **advanced ASGI patterns**, and **10 progressive projects**.

---

## 1. FastAPI Introduction

**FastAPI** is a modern, high-performance Python web framework for building APIs using standard **Python type hints**, **Starlette** (ASGI web toolkit), and **Pydantic v2** (runtime data validation & serialization). It automatically generates **OpenAPI 3.1** specifications, interactive **Swagger UI** (`/docs`), and **ReDoc** (`/redoc`) documentation directly from your Python code.

---

## 2. Learning Objectives

By completing this curriculum, you will be able to:

1. Explain client-server architecture, HTTP/HTTPS, REST principles, JSON, status codes, ASGI, and Uvicorn from first principles.
2. Build, validate, and document REST APIs with **FastAPI**, **Pydantic v2**, **Dependency Injection**, and **custom error handlers**.
3. Test and debug APIs fluently using **Swagger UI (`/docs`)**, **Postman** (including scripts, variables, Collection Runner, and Newman), and automated **`pytest` / `httpx` / `unittest`** suites.
4. Integrate relational databases (**SQLite3**, **MySQL**, **SQLAlchemy 2.x ORM**, **Alembic** migrations) safely without SQL injection or N+1 query bugs.
5. Implement modern authentication and authorization (**Argon2id** hashing, **OAuth2**, **JWT**, refresh token rotation, **RBAC**), file uploads/downloads, middleware, **CORS**, **BackgroundTasks**, and **WebSockets**.
6. Structure, containerize (**Docker** / **Docker Compose**), monitor, and deploy scalable, production-grade FastAPI services.

---

## 3. Prerequisites

- **Basic Python** knowledge (functions, decorators, dicts/lists, classes, exceptions, type hints). Need a refresher? Start with the parent repository's core modules (`1-Python Basics/` through `9-Advance Python Concepts/`).
- **Python 3.12+** recommended (core notebooks were executed and verified live on **Python 3.14.11** with `fastapi 0.169.1`, `pydantic 2.14.4`, and `starlette 1.11.2`).
- **No prior backend, HTTP, database, or Postman experience required.**

---

## 4. Installation Instructions

All dependencies are listed in [`requirements.txt`](requirements.txt).

> **Note on Live Execution inside Notebooks:** Core FastAPI/Pydantic/Starlette/SQLite3 notebooks run **live** via an inline stdlib `asgi_request()` helper so you see **real HTTP status codes, headers, and JSON bodies** right inside Jupyter. Cells that require optional packages (`uvicorn`, `httpx`, `SQLAlchemy`, `alembic`, `PyMySQL`, `PyJWT`, `pwdlib[argon2]`, `python-multipart`, `email-validator`, `pytest`, `aiosqlite`, `websockets`, `pydantic-settings`) are marked non-executing with exact `pip install` commands and **zero fabricated outputs**.

---

## 5. Conda Environment Setup

```bash
conda create -n fastapi-bootcamp python=3.12 -y
conda activate fastapi-bootcamp
pip install -r FastAPI/requirements.txt
```

To create an environment inside a specific project folder:
```bash
conda create -p ./venv python=3.12 -y
conda activate ./venv
```

---

## 6. Virtual Environment (`venv`) Setup (Recommended Workflow)

### macOS / Linux
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r FastAPI/requirements.txt
```

### Windows (PowerShell)
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r FastAPI/requirements.txt
```

Launch JupyterLab:
```bash
jupyter lab
```

---

## 7. Running Your First Application & Uvicorn Commands

Save a minimal app as `main.py`:
```python
from fastapi import FastAPI

app = FastAPI(title="My First API")

@app.get("/")
def read_root():
    return {"message": "Hello from FastAPI!"}
```

Common **Uvicorn** commands:

| Command | Purpose |
| :--- | :--- |
| `uvicorn main:app --reload` | Local development with auto-reload on file save |
| `uvicorn main:app --host 0.0.0.0 --port 8080` | Bind all interfaces on custom port `8080` |
| `uvicorn main:app --workers 4` | Run 4 worker processes (production, without `--reload`) |
| `uvicorn app.main:app --reload` | Run app inside an `app/` package directory |
| `uvicorn main:app --proxy-headers` | Respect `X-Forwarded-*` headers behind Nginx/Caddy |
| `fastapi dev main.py` | FastAPI CLI dev server (with auto-reload) |
| `fastapi run main.py` | FastAPI CLI production server |

---

## 8. Swagger UI & ReDoc Usage

Once Uvicorn is running on `http://127.0.0.1:8000`:

1. **Swagger UI:** Open [`http://127.0.0.1:8000/docs`](http://127.0.0.1:8000/docs)
   - Click an endpoint → click **Try it out** → fill in path/query/JSON body → click **Execute** → inspect the generated `curl`, Request URL, status code, headers, and JSON response.
   - Use **Authorize** at the top right to attach Bearer/OAuth2 tokens.
2. **ReDoc:** Open [`http://127.0.0.1:8000/redoc`](http://127.0.0.1:8000/redoc) for clean, readable API reference docs.
3. **Raw OpenAPI 3.1 JSON:** Open [`http://127.0.0.1:8000/openapi.json`](http://127.0.0.1:8000/openapi.json).

For a click-by-click walkthrough, see **Module 16**.

---

## 9. Postman Setup

1. Download **Postman** from [postman.com/downloads](https://www.postman.com/downloads/).
2. Create a **Workspace** → create a **Collection** (e.g., `FastAPI Bootcamp`).
3. Create an **Environment** with variable `base_url = http://127.0.0.1:8000`.
4. Add requests using `{{base_url}}/users/101`, configure **Params**, **Headers**, **Body → raw → JSON**, and **Authorization**.
5. Click **Send** and inspect Status, Body, Headers, Time, and Size.

> **CORS Reminder:** Postman does **not** enforce browser Same-Origin Policy. Always test CORS rules in a real browser (see **Module 25**).

For the complete beginner-to-advanced Postman guide, see **Module 17**.

---

## 10. Complete Module-Wise Table of Contents

### Stage 1 — Foundations (Modules 01–05)
| Module | Notebook | Topics Covered |
| :---: | :--- | :--- |
| 01 | [01_introduction_to_fastapi.ipynb](01_Introduction_to_FastAPI/01_introduction_to_fastapi.ipynb) | Backend dev, APIs, REST, FastAPI vs Flask vs Django, architecture |
| 02 | [01_backend_and_api_fundamentals.ipynb](02_Backend_and_API_Fundamentals/01_backend_and_api_fundamentals.ipynb) | Client-server, HTTP/HTTPS, URL, DNS, headers, JSON, status codes, REST |
| 03 | [01_environment_and_project_setup.ipynb](03_Environment_and_Project_Setup/01_environment_and_project_setup.ipynb) | Conda & `venv`, `pip`, `requirements.txt`, `pyproject.toml`, `.env`, VS Code |
| 04 | [01_first_fastapi_application.ipynb](04_First_FastAPI_Application/01_first_fastapi_application.ipynb) | `FastAPI()`, decorators, GET routes, line-by-line walkthrough, startup |
| 05 | [01_uvicorn_and_asgi.ipynb](05_Uvicorn_and_ASGI/01_uvicorn_and_asgi.ipynb) | ASGI vs WSGI, raw ASGI demo, event loop, lifecycle, Uvicorn CLI & workers |

### Stage 2 — Routing, Inputs, Validation & Responses (Modules 06–15)
| Module | Notebook | Topics Covered |
| :---: | :--- | :--- |
| 06 | [01_routing_and_path_operations.ipynb](06_Routing_and_Path_Operations/01_routing_and_path_operations.ipynb) | Routes, decorators, dynamic paths, route ordering trap, sync vs async |
| 07 | [01_http_methods_and_status_codes.ipynb](07_HTTP_Methods_and_Status_Codes/01_http_methods_and_status_codes.ipynb) | GET/POST/PUT/PATCH/DELETE, all 2xx/4xx/5xx codes (incl. RFC 9110 `422`) |
| 08 | [01_path_parameters.ipynb](08_Path_Parameters/01_path_parameters.ipynb) | Types, `UUID`, `Enum`, `Path()` constraints, ordering, `{path:path}` |
| 09 | [01_query_parameters.ipynb](09_Query_Parameters/01_query_parameters.ipynb) | Optional/required/bool/list, pagination, filtering, sorting, `Query()` |
| 10 | [01_request_body_and_json.ipynb](10_Request_Body_and_JSON/01_request_body_and_json.ipynb) | JSON fundamentals, nested bodies, `embed=True`, path+query+body |
| 11 | [01_pydantic_and_data_validation.ipynb](11_Pydantic_and_Data_Validation/01_pydantic_and_data_validation.ipynb) | Pydantic v2 `BaseModel`, `Field()`, validators, `ConfigDict`, V1→V2, errors |
| 12 | [01_request_headers_and_cookies.ipynb](12_Request_Headers_and_Cookies/01_request_headers_and_cookies.ipynb) | `Header()`, `Cookie()`, Header/Cookie models, `set_cookie`, `delete_cookie` |
| 13 | [01_response_models_and_responses.ipynb](13_Response_Models_and_Responses/01_response_models_and_responses.ipynb) | `response_model`, filtering, JSON/HTML/Plain/Redirect/File/Streaming |
| 14 | [01_error_handling.ipynb](14_Error_Handling/01_error_handling.ipynb) | `HTTPException`, `RequestValidationError`, custom handlers, RFC 9457 |
| 15 | [01_dependency_injection.ipynb](15_Dependency_Injection/01_dependency_injection.ipynb) | `Depends()`, functions/classes, nested DI, `yield` cleanup, overrides |

### Stage 3 — Tooling, CRUD & Databases (Modules 16–20)
| Module | Notebook | Topics Covered |
| :---: | :--- | :--- |
| 16 | [01_swagger_ui_fundamentals.ipynb](16_Swagger_UI_and_OpenAPI/01_swagger_ui_fundamentals.ipynb) | OpenAPI 3.1, `/docs`, `/redoc`, `/openapi.json`, click-by-click Try it out |
| 16 | [02_openapi_customization_and_docs.ipynb](16_Swagger_UI_and_OpenAPI/02_openapi_customization_and_docs.ipynb) | Summaries, tags, `responses=`, schema examples, metadata, custom URLs |
| 17 | [01_postman_fundamentals_and_requests.ipynb](17_Postman_API_Testing/01_postman_fundamentals_and_requests.ipynb) | Workspaces, Collections, Environments, every HTTP method & body type |
| 17 | [02_postman_responses_and_advanced_testing.ipynb](17_Postman_API_Testing/02_postman_responses_and_advanced_testing.ipynb) | Variable scopes, pre/post scripts, `pm.test`, Runner, Newman, v2.1 JSON |
| 18 | [01_crud_student_and_product_apis.ipynb](18_CRUD_API_Development/01_crud_student_and_product_apis.ipynb) | Complete Student & Product CRUD APIs, validation, pagination, E2E tests |
| 19 | [01_database_integration_sqlite_mysql.ipynb](19_Database_Integration/01_database_integration_sqlite_mysql.ipynb) | SQLite3 live CRUD, SQLi prevention, transactions, MySQL pooling & URIs |
| 20 | [01_sqlalchemy_orm_and_alembic.ipynb](20_SQLAlchemy_and_ORM/01_sqlalchemy_orm_and_alembic.ipynb) | SQLAlchemy 2.x `Mapped`/`mapped_column`, relationships, N+1, Alembic |

### Stage 4 — Security, Files, Async & Real-Time (Modules 21–27)
| Module | Notebook | Topics Covered |
| :---: | :--- | :--- |
| 21 | [01_authentication_and_authorization.ipynb](21_Authentication_and_Authorization/01_authentication_and_authorization.ipynb) | AuthN vs AuthZ, Argon2id vs `passlib`, OAuth2, OAuth 2.1 notes, RBAC |
| 22 | [01_jwt_and_api_security.ipynb](22_JWT_and_Security/01_jwt_and_api_security.ipynb) | JWT anatomy, HS256 demo, `PyJWT`, refresh rotation, OWASP API Top 10 |
| 23 | [01_file_upload_and_download.ipynb](23_File_Upload_and_Download/01_file_upload_and_download.ipynb) | `UploadFile`, multipart, magic bytes, size limits, traversal defense, downloads |
| 24 | [01_background_tasks.ipynb](24_Background_Tasks/01_background_tasks.ipynb) | `BackgroundTasks`, `202 Accepted`, DI tasks, limits, external queues |
| 25 | [01_middleware_and_cors.ipynb](25_Middleware_and_CORS/01_middleware_and_cors.ipynb) | Onion lifecycle, ASGI middleware, `GZip`/`TrustedHost`, `CORSMiddleware` |
| 26 | [01_async_and_await.ipynb](26_Async_and_Await/01_async_and_await.ipynb) | `async`/`await`, event loop, `gather`/`TaskGroup`, blocking vs threadpool |
| 27 | [01_websockets_and_realtime_chat.ipynb](27_WebSockets/01_websockets_and_realtime_chat.ipynb) | `ws://`/`wss://`, handshake, `ConnectionManager`, auth, live room chat |

### Stage 5 — Architecture, Testing, Production & Mastery (Modules 28–32)
| Module | Notebook | Topics Covered |
| :---: | :--- | :--- |
| 28 | [01_api_versioning_and_apirouter.ipynb](28_API_Versioning/01_api_versioning_and_apirouter.ipynb) | URL/header/query strategies, `APIRouter`, v1/v2, deprecation headers |
| 29 | [01_project_structure_and_scalability.ipynb](29_Project_Structure_and_Scalability/01_project_structure_and_scalability.ipynb) | Layered repo/service design, app factory, `lifespan`, config management |
| 30 | [01_testing_and_debugging.ipynb](30_Testing_and_Debugging/01_testing_and_debugging.ipynb) | `pytest`/`httpx` `ASGITransport`, `unittest`, overrides, DB tests, `pdb` |
| 31 | [01_deployment_and_production.ipynb](31_Deployment_and_Production/01_deployment_and_production.ipynb) | Workers, Dockerfile, Compose, migrations, Nginx/HTTPS, health checks |
| 32 | [01_advanced_fastapi.ipynb](32_Advanced_FastAPI/01_advanced_fastapi.ipynb) | `AsyncExitStack`, custom `APIRoute`, SSE, ETag/304, rate limit, `/metrics` |

---

## 11. Learning Roadmap (Beginner → Production)

```mermaid
flowchart LR
    S1["Stage 1: Foundations<br/>Modules 01–05"] --> S2["Stage 2: Core APIs<br/>Modules 06–15"]
    S2 --> S3["Stage 3: Docs, Postman & DB<br/>Modules 16–20"]
    S3 --> S4["Stage 4: Security & Async<br/>Modules 21–27"]
    S4 --> S5["Stage 5: Scale & Deploy<br/>Modules 28–32"]
    S5 --> S6["10 Progressive Projects<br/>Projects/01–10"]
```

---

## 12. Progressive Practical Projects (`Projects/`)

| # | Project Notebook | Level | Key Concepts Applied |
| :---: | :--- | :---: | :--- |
| 01 | [01_hello_world_api.ipynb](Projects/01_hello_world_api.ipynb) | Beginner | `FastAPI()`, `/`, `/health`, `/greet/{name}`, OpenAPI |
| 02 | [02_student_information_api.ipynb](Projects/02_student_information_api.ipynb) | Beginner | Path & query params, `Enum`, pagination, 404/422 |
| 03 | [03_student_management_crud_api.ipynb](Projects/03_student_management_crud_api.ipynb) | Beginner+ | In-memory CRUD, Pydantic v2 schemas, 409 conflict |
| 04 | [04_product_management_api.ipynb](Projects/04_product_management_api.ipynb) | Intermediate | `Decimal` prices, SKU validation, stock `PATCH`, custom errors |
| 05 | [05_todo_application_api.ipynb](Projects/05_todo_application_api.ipynb) | Intermediate | SQLite3 persistence, `Depends(get_db)`, stats, async unit tests |
| 06 | [06_mysql_database_api.ipynb](Projects/06_mysql_database_api.ipynb) | Intermediate | SQLAlchemy 2.x + MySQL pooling + live SQLite3 mirror |
| 07 | [07_authentication_and_jwt_api.ipynb](Projects/07_authentication_and_jwt_api.ipynb) | Intermediate+ | Registration/login, `scrypt`/Argon2id, HS256 JWT, RBAC |
| 08 | [08_file_upload_api.ipynb](Projects/08_file_upload_api.ipynb) | Intermediate+ | Multipart, magic bytes, traversal defense, SQLite meta, downloads |
| 09 | [09_blog_backend_api.ipynb](Projects/09_blog_backend_api.ipynb) | Advanced | Users/Posts/Comments/M2M Tags, slugs, ownership, background tasks |
| 10 | [10_complete_student_management_backend.ipynb](Projects/10_complete_student_management_backend.ipynb) | Capstone | `/api/v1`, layered architecture, `lifespan`, RBAC, GPA, middleware, CORS, tests |

---

## 13. Recommended Learning Sequence

1. Work straight through **Modules 01–05** and build **Project 01**.
2. Complete **Modules 06–11** and build **Projects 02–04**.
3. Master **Modules 12–17** (Swagger UI & Postman) so you can inspect and test every endpoint confidently.
4. Build **Project 05**, then study **Modules 18–20** and **Project 06**.
5. Complete **Modules 21–24** and build **Projects 07–09**.
6. Finish **Modules 25–32** and complete the **Capstone Project 10**.

---

## 14. Official Documentation Links

- **FastAPI Docs:** [https://fastapi.tiangolo.com/](https://fastapi.tiangolo.com/)
- **Pydantic v2 Docs:** [https://docs.pydantic.dev/latest/](https://docs.pydantic.dev/latest/)
- **Starlette Docs:** [https://www.starlette.io/](https://www.starlette.io/)
- **Uvicorn Docs:** [https://www.uvicorn.org/](https://www.uvicorn.org/)
- **SQLAlchemy 2.0 Docs:** [https://docs.sqlalchemy.org/en/20/](https://docs.sqlalchemy.org/en/20/)
- **Alembic Docs:** [https://alembic.sqlalchemy.org/](https://alembic.sqlalchemy.org/)
- **Postman Learning Center:** [https://learning.postman.com/docs/](https://learning.postman.com/docs/)
- **OpenAPI Specification:** [https://spec.openapis.org/oas/latest.html](https://spec.openapis.org/oas/latest.html)
- **OWASP API Security Top 10:** [https://owasp.org/API-Security/](https://owasp.org/API-Security/)

---

## 15. Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `uvicorn: command not found` | Virtual env not activated or Uvicorn not installed | Activate `.venv` and run `pip install "uvicorn[standard]"` |
| `Error loading ASGI app. Could not import module "main"` | Running Uvicorn from the wrong directory | `cd` into the folder containing `main.py` or pass `pkg.main:app` |
| `Address already in use` | Another process occupies port `8000` | Pass `--port 8001` or stop the previous server |
| `Form data requires "python-multipart"` | Missing multipart parser for `Form`/`UploadFile` | `pip install python-multipart` |
| `email-validator is not installed` | Using `EmailStr` without its optional dependency | `pip install email-validator` |
| Browser reports CORS error, Postman works | Missing `CORSMiddleware` or wrong origin | Configure `allow_origins` with exact origin (incl. port); see Module 25 |
| Route `/users/me` returns `422` | Defined *after* `/users/{user_id}` | Place static routes **before** parameterized routes; see Module 06 |
| `422 Unprocessable Content` | JSON body/param fails Pydantic type or constraint | Inspect `detail[].loc` and `detail[].msg` in the JSON error response |

---

*Maintained by Mukunda — Happy API building!*
