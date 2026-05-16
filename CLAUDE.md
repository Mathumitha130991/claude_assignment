# CLAUDE.md — Flask (pallets/flask)

## Project Overview
Flask is a lightweight WSGI web application framework in Python. It wraps Werkzeug (WSGI toolkit) and Jinja2 (templating) and is designed for extensibility. Version: `3.2.0.dev`. Requires Python ≥ 3.10.

## Repository Layout

```
src/flask/
├── app.py              # Flask class — the central WSGI app object (1625 lines)
├── cli.py              # Click-based CLI for `flask run`, `flask shell` (1127 lines)
├── ctx.py              # AppContext (merged with RequestContext in 3.2) (540 lines)
├── globals.py          # ContextVar-backed proxies: request, session, g, current_app
├── sessions.py         # SecureCookieSession + SessionInterface (385 lines)
├── config.py           # Config dict with from_envvar/from_pyfile/from_object
├── helpers.py          # send_file, url_for, get_flashed_messages (682 lines)
├── blueprints.py       # Blueprint (thin subclass of sansio/blueprints.py)
├── wrappers.py         # Request and Response subclassing Werkzeug
├── templating.py       # Jinja2 Environment wired to Flask
├── views.py            # MethodView class-based views
├── signals.py          # Blinker signals (request_started, etc.)
├── typing.py           # Type aliases for callbacks
├── sansio/
│   ├── app.py          # App base class (I/O-free core logic, 1013 lines)
│   ├── scaffold.py     # Scaffold — shared base for App and Blueprint (792 lines)
│   └── blueprints.py   # Blueprint registration logic (692 lines)
└── json/
    ├── provider.py     # DefaultJSONProvider
    └── tag.py          # Tagged JSON serializer for sessions
```

## Key Concepts

### Inheritance Chain
`Scaffold → App (sansio) → Flask`  
`Scaffold → Blueprint (sansio) → Blueprint`

`Scaffold` holds all route/error registration decorators (`@route`, `@errorhandler`, `@before_request`, etc.). `App` adds config, JSON, URL map, logger. `Flask` adds the actual WSGI machinery.

### Request Lifecycle
1. WSGI server calls `Flask.__call__(environ, start_response)` → `Flask.wsgi_app()`
2. `wsgi_app` creates an `AppContext` via `request_context(environ)` and pushes it
3. `full_dispatch_request()` fires `request_started` signal → `preprocess_request()` → `dispatch_request()`
4. `dispatch_request()` looks up `view_functions[rule.endpoint]` and calls it
5. Response is finalized via `make_response()` → `process_response()` → `request_finished` signal
6. Context is popped (teardown functions run, signals fire)

### Context System
- `AppContext` (merged with `RequestContext` in Flask 3.2) is stored in a `ContextVar` (`_cv_app`)
- `globals.py` exposes `request`, `session`, `g`, `current_app` as `LocalProxy` objects backed by that `ContextVar`
- This makes thread-safety and async support work without globals

### Sessions
- Default: `SecureCookieSessionInterface` — signs cookie data with `SECRET_KEY` using `itsdangerous.URLSafeTimedSerializer`
- If `SECRET_KEY` is not set, `get_signing_serializer()` returns `None` and session is a `NullSession`
- `max_age` is enforced from `PERMANENT_SESSION_LIFETIME` (default 31 days)

### Blueprints
- `Blueprint` registers routes/handlers in `deferred_functions` list
- At `register()` time, each deferred function is called with a `BlueprintSetupState`
- URL prefixes and `url_prefix` are applied at registration, not at route-definition time

## Entry Points
- **WSGI**: `flask.app.Flask.__call__` → `wsgi_app()`
- **CLI**: `flask.cli:main` (Click group)
- **Import**: `from flask import Flask` (re-exported via `src/flask/__init__.py`)

## External Dependencies
| Package | Role |
|---|---|
| `werkzeug` | WSGI, routing (`Map`, `Rule`), `Request`/`Response`, `run_simple` dev server |
| `jinja2` | Template rendering |
| `click` | CLI (`flask run`, `flask shell`) |
| `itsdangerous` | Session cookie signing |
| `blinker` | Signals (`request_started`, `request_finished`, etc.) |
| `markupsafe` | HTML escaping (Jinja2 dependency) |

## Common Commands

```bash
# Run dev server
flask --app myapp run --debug

# Open shell with app context
flask --app myapp shell

# Run with dotenv
pip install python-dotenv
flask --app myapp run

# Tests
pytest tests/

# Type checking
mypy && pyright
```

## Important Patterns

### App Factory
```python
def create_app(config=None):
    app = Flask(__name__)
    app.config.from_object(config or "config.DefaultConfig")
    # register blueprints
    return app
```

### Blueprint Registration
```python
bp = Blueprint("auth", __name__, url_prefix="/auth")

@bp.route("/login")
def login(): ...

app.register_blueprint(bp)
```

### Custom Session Backend
Subclass `SessionInterface` and override `open_session` / `save_session`.

## Context / Gotchas for Claude

- **`RequestContext` is deprecated** — Flask 3.2 merged it into `AppContext`. References to `RequestContext` will show a `DeprecationWarning`. Use `AppContext` instead.
- **`should_ignore_error` is deprecated** — removed in Flask 3.3.
- **`view_functions` dict** — keyed by endpoint name, not URL. Use `url_for(endpoint_name)` to build URLs.
- **Async support** — `ensure_sync()` wraps async view functions so they can be called synchronously. Full async support requires `asgiref` optional dep.
- **`sansio/` layer** — I/O-free so tests can run without a real WSGI server. Don't confuse with `app.py` — both have an `App` class.
- **Context proxies fail outside context** — `request`, `g`, `session` raise `RuntimeError` if accessed outside a pushed context. This is intentional, not a bug.
