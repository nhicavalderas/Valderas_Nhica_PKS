# Python Flask APIs

> **Flask** is a lightweight WSGI web framework for Python. This document covers production-ready patterns: the app factory, Blueprints, SQLAlchemy, Marshmallow, JWT authentication, and CORS — all wired together in a mini API example.

---

## Table of Contents
1. [App Factory Pattern](#1-app-factory-pattern)
2. [Route Decorators](#2-route-decorators)
3. [Request & Response Objects](#3-request--response-objects)
4. [Blueprints for Modular Routing](#4-blueprints-for-modular-routing)
5. [Flask-SQLAlchemy ORM](#5-flask-sqlalchemy-orm)
6. [Marshmallow Serialization](#6-marshmallow-serialization)
7. [JWT with Flask-JWT-Extended](#7-jwt-with-flask-jwt-extended)
8. [CORS with flask-cors](#8-cors-with-flask-cors)
9. [Complete Mini API Example](#9-complete-mini-api-example)
10. [External References](#external-references)

---

## 1. App Factory Pattern

The **app factory** pattern avoids circular imports and makes the app testable by deferring creation.

### Project Structure

```
my_api/
├── app/
│   ├── __init__.py        ← create_app() factory
│   ├── config.py          ← Config classes
│   ├── extensions.py      ← db, jwt, ma instances
│   ├── models/
│   │   └── user.py
│   ├── schemas/
│   │   └── user_schema.py
│   └── routes/
│       ├── auth.py        ← Blueprint
│       └── users.py       ← Blueprint
├── migrations/            ← Flask-Migrate
├── tests/
│   └── test_auth.py
├── .env
└── run.py                 ← Entry point
```

### `app/__init__.py`

```python
from flask import Flask
from .extensions import db, jwt, ma, cors
from .config import config_map

def create_app(config_name: str = "development") -> Flask:
    app = Flask(__name__)
    app.config.from_object(config_map[config_name])

    # Initialize extensions
    db.init_app(app)
    jwt.init_app(app)
    ma.init_app(app)
    cors.init_app(app, resources={r"/api/*": {"origins": app.config["ALLOWED_ORIGINS"]}})

    # Register Blueprints
    from .routes.auth import auth_bp
    from .routes.users import users_bp
    app.register_blueprint(auth_bp, url_prefix="/api/auth")
    app.register_blueprint(users_bp, url_prefix="/api/users")

    return app
```

### `app/config.py`

```python
import os

class BaseConfig:
    SECRET_KEY = os.environ.get("SECRET_KEY", "dev-secret")
    SQLALCHEMY_TRACK_MODIFICATIONS = False
    JWT_ACCESS_TOKEN_EXPIRES = 3600       # 1 hour
    JWT_REFRESH_TOKEN_EXPIRES = 2592000   # 30 days
    ALLOWED_ORIGINS = ["http://localhost:3000"]

class DevelopmentConfig(BaseConfig):
    DEBUG = True
    SQLALCHEMY_DATABASE_URI = os.environ.get("DEV_DATABASE_URL", "sqlite:///dev.db")

class ProductionConfig(BaseConfig):
    DEBUG = False
    SQLALCHEMY_DATABASE_URI = os.environ.get("DATABASE_URL")
    ALLOWED_ORIGINS = ["https://myapp.com"]

config_map = {
    "development": DevelopmentConfig,
    "production": ProductionConfig,
}
```

### `run.py`

```python
from app import create_app

app = create_app("development")

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

---

## 2. Route Decorators

```python
from flask import Blueprint, jsonify, request

bp = Blueprint("example", __name__)

@bp.route("/items", methods=["GET"])
def get_items():
    return jsonify({"items": []}), 200

@bp.route("/items/<int:item_id>", methods=["GET"])
def get_item(item_id: int):
    return jsonify({"id": item_id}), 200

@bp.route("/items", methods=["POST"])
def create_item():
    data = request.get_json()
    return jsonify(data), 201

@bp.route("/items/<int:item_id>", methods=["PUT"])
def update_item(item_id: int):
    data = request.get_json()
    return jsonify({"id": item_id, **data}), 200

@bp.route("/items/<int:item_id>", methods=["DELETE"])
def delete_item(item_id: int):
    return "", 204
```

| Decorator | HTTP Method | Typical Status |
|---|---|---|
| `GET /resource` | Read collection | 200 |
| `GET /resource/<id>` | Read single | 200 or 404 |
| `POST /resource` | Create | 201 |
| `PUT /resource/<id>` | Full update | 200 |
| `PATCH /resource/<id>` | Partial update | 200 |
| `DELETE /resource/<id>` | Delete | 204 |

---

## 3. Request & Response Objects

```python
from flask import request, jsonify, abort, make_response

# Reading request data
data        = request.get_json()          # JSON body → dict
form_data   = request.form.get("field")   # form-encoded
file        = request.files.get("upload") # multipart file
query_param = request.args.get("page", 1, type=int)  # ?page=2
headers_val = request.headers.get("Authorization")

# Building responses
response = jsonify({"message": "created", "id": 42})
response.status_code = 201
response.headers["X-Custom-Header"] = "value"

# Abort with HTTP error
abort(404, description="Resource not found")

# Custom error handler
from flask import Flask
def register_error_handlers(app: Flask):
    @app.errorhandler(404)
    def not_found(err):
        return jsonify({"error": str(err)}), 404

    @app.errorhandler(422)
    def unprocessable(err):
        return jsonify({"error": "Validation failed", "messages": err.data}), 422
```

---

## 4. Blueprints for Modular Routing

A **Blueprint** groups related routes, error handlers, and templates.

```python
# app/routes/users.py
from flask import Blueprint, jsonify
from flask_jwt_extended import jwt_required, get_jwt_identity
from ..extensions import db
from ..models.user import User
from ..schemas.user_schema import UserSchema

users_bp = Blueprint("users", __name__)
user_schema  = UserSchema()
users_schema = UserSchema(many=True)

@users_bp.route("/me", methods=["GET"])
@jwt_required()
def get_me():
    user_id = get_jwt_identity()
    user = User.query.get_or_404(user_id)
    return jsonify(user_schema.dump(user)), 200

@users_bp.route("/", methods=["GET"])
@jwt_required()
def list_users():
    users = User.query.all()
    return jsonify(users_schema.dump(users)), 200
```

### Blueprint Registration Summary

```
app.register_blueprint(auth_bp,  url_prefix="/api/auth")
  → /api/auth/register  POST
  → /api/auth/login     POST
  → /api/auth/refresh   POST

app.register_blueprint(users_bp, url_prefix="/api/users")
  → /api/users/me       GET
  → /api/users/         GET
```

---

## 5. Flask-SQLAlchemy ORM

### Installation

```bash
pip install flask-sqlalchemy flask-migrate
```

### Model Definition

```python
# app/models/user.py
from datetime import datetime
from ..extensions import db

class User(db.Model):
    __tablename__ = "users"

    id         = db.Column(db.Integer, primary_key=True)
    email      = db.Column(db.String(120), unique=True, nullable=False, index=True)
    username   = db.Column(db.String(80),  unique=True, nullable=False)
    password   = db.Column(db.String(200), nullable=False)  # hashed
    is_active  = db.Column(db.Boolean, default=True)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)

    # Relationship (one-to-many)
    posts = db.relationship("Post", back_populates="author", lazy="dynamic")

    def __repr__(self):
        return f"<User {self.username}>"
```

### Common ORM Queries

```python
# Create
user = User(email="jane@example.com", username="jane", password=hashed_pw)
db.session.add(user)
db.session.commit()

# Read
user = User.query.get(1)                         # by primary key
user = User.query.filter_by(email="j@e.com").first()
users = User.query.filter(User.is_active == True).all()
users = User.query.order_by(User.created_at.desc()).paginate(page=1, per_page=10)

# Update
user.username = "jane_doe"
db.session.commit()

# Delete
db.session.delete(user)
db.session.commit()
```

### Migrations with Flask-Migrate

```bash
flask db init          # create migrations/ folder (once)
flask db migrate -m "add users table"
flask db upgrade       # apply to DB
flask db downgrade     # rollback one revision
```

---

## 6. Marshmallow Serialization

**Marshmallow** handles serialization (object → JSON) and deserialization + validation (JSON → object).

```bash
pip install marshmallow flask-marshmallow marshmallow-sqlalchemy
```

```python
# app/schemas/user_schema.py
from marshmallow_sqlalchemy import SQLAlchemyAutoSchema
from marshmallow import fields, validate, validates, ValidationError
from ..models.user import User

class UserSchema(SQLAlchemyAutoSchema):
    class Meta:
        model = User
        load_instance = True       # deserialize to User instances
        exclude = ("password",)    # never serialize password

    email = fields.Email(required=True)
    username = fields.Str(required=True, validate=validate.Length(min=3, max=80))

    @validates("email")
    def validate_email_unique(self, value):
        if User.query.filter_by(email=value).first():
            raise ValidationError("Email already registered.")
```

### Using the Schema in a Route

```python
from marshmallow import ValidationError

@auth_bp.route("/register", methods=["POST"])
def register():
    schema = UserSchema()
    try:
        user = schema.load(request.get_json())  # validates + creates User instance
    except ValidationError as err:
        return jsonify({"errors": err.messages}), 422

    db.session.add(user)
    db.session.commit()
    return jsonify(schema.dump(user)), 201
```

---

## 7. JWT with Flask-JWT-Extended

```bash
pip install flask-jwt-extended
```

```python
# app/extensions.py
from flask_jwt_extended import JWTManager
jwt = JWTManager()

# app/routes/auth.py
from flask import Blueprint, jsonify, request
from flask_jwt_extended import (
    create_access_token, create_refresh_token,
    jwt_required, get_jwt_identity
)
from werkzeug.security import generate_password_hash, check_password_hash
from ..extensions import db
from ..models.user import User

auth_bp = Blueprint("auth", __name__)

@auth_bp.route("/login", methods=["POST"])
def login():
    data = request.get_json()
    user = User.query.filter_by(email=data["email"]).first()

    if not user or not check_password_hash(user.password, data["password"]):
        return jsonify({"error": "Invalid credentials"}), 401

    access_token  = create_access_token(identity=user.id)
    refresh_token = create_refresh_token(identity=user.id)

    return jsonify(access_token=access_token, refresh_token=refresh_token), 200

@auth_bp.route("/refresh", methods=["POST"])
@jwt_required(refresh=True)
def refresh():
    user_id = get_jwt_identity()
    new_access_token = create_access_token(identity=user_id)
    return jsonify(access_token=new_access_token), 200

@auth_bp.route("/protected", methods=["GET"])
@jwt_required()
def protected():
    current_user_id = get_jwt_identity()
    return jsonify(user_id=current_user_id), 200
```

| Token | Expiry (suggested) | Usage |
|---|---|---|
| `access_token` | 15 min – 1 hour | Sent in `Authorization: Bearer <token>` header |
| `refresh_token` | 7–30 days | Sent to `/refresh` endpoint to get new access token |

---

## 8. CORS with flask-cors

```bash
pip install flask-cors
```

```python
# app/extensions.py
from flask_cors import CORS
cors = CORS()

# In create_app():
cors.init_app(app, resources={
    r"/api/*": {
        "origins": ["http://localhost:3000", "https://myapp.com"],
        "methods": ["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
        "allow_headers": ["Content-Type", "Authorization"],
        "supports_credentials": True,
    }
})
```

---

## 9. Complete Mini API Example

A minimal but complete "Notes" API combining all the above patterns.

```
GET    /api/notes         → list all notes for current user
POST   /api/notes         → create a note
GET    /api/notes/<id>    → get a single note
PUT    /api/notes/<id>    → update a note
DELETE /api/notes/<id>    → delete a note
```

```python
# app/models/note.py
from datetime import datetime
from ..extensions import db

class Note(db.Model):
    __tablename__ = "notes"
    id         = db.Column(db.Integer, primary_key=True)
    title      = db.Column(db.String(200), nullable=False)
    content    = db.Column(db.Text, nullable=True)
    user_id    = db.Column(db.Integer, db.ForeignKey("users.id"), nullable=False)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)
    updated_at = db.Column(db.DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)

# app/schemas/note_schema.py
from marshmallow_sqlalchemy import SQLAlchemyAutoSchema
from marshmallow import fields, validate
from ..models.note import Note

class NoteSchema(SQLAlchemyAutoSchema):
    class Meta:
        model   = Note
        load_instance = True
        include_fk    = True
    title   = fields.Str(required=True, validate=validate.Length(min=1, max=200))
    content = fields.Str(load_default="")

# app/routes/notes.py
from flask import Blueprint, jsonify, request
from flask_jwt_extended import jwt_required, get_jwt_identity
from marshmallow import ValidationError
from ..extensions import db
from ..models.note import Note
from ..schemas.note_schema import NoteSchema

notes_bp    = Blueprint("notes", __name__)
note_schema  = NoteSchema()
notes_schema = NoteSchema(many=True)

@notes_bp.route("/", methods=["GET"])
@jwt_required()
def list_notes():
    user_id = get_jwt_identity()
    notes   = Note.query.filter_by(user_id=user_id).order_by(Note.created_at.desc()).all()
    return jsonify(notes_schema.dump(notes)), 200

@notes_bp.route("/", methods=["POST"])
@jwt_required()
def create_note():
    user_id = get_jwt_identity()
    payload = request.get_json() or {}
    payload["user_id"] = user_id
    try:
        note = note_schema.load(payload)
    except ValidationError as err:
        return jsonify({"errors": err.messages}), 422
    db.session.add(note)
    db.session.commit()
    return jsonify(note_schema.dump(note)), 201

@notes_bp.route("/<int:note_id>", methods=["GET"])
@jwt_required()
def get_note(note_id: int):
    user_id = get_jwt_identity()
    note    = Note.query.filter_by(id=note_id, user_id=user_id).first_or_404()
    return jsonify(note_schema.dump(note)), 200

@notes_bp.route("/<int:note_id>", methods=["PUT"])
@jwt_required()
def update_note(note_id: int):
    user_id = get_jwt_identity()
    note    = Note.query.filter_by(id=note_id, user_id=user_id).first_or_404()
    payload = request.get_json() or {}
    payload["user_id"] = user_id
    try:
        updated = note_schema.load(payload, instance=note)
    except ValidationError as err:
        return jsonify({"errors": err.messages}), 422
    db.session.commit()
    return jsonify(note_schema.dump(updated)), 200

@notes_bp.route("/<int:note_id>", methods=["DELETE"])
@jwt_required()
def delete_note(note_id: int):
    user_id = get_jwt_identity()
    note    = Note.query.filter_by(id=note_id, user_id=user_id).first_or_404()
    db.session.delete(note)
    db.session.commit()
    return "", 204
```

### Quick Start

```bash
pip install flask flask-sqlalchemy flask-migrate flask-jwt-extended \
            flask-cors marshmallow flask-marshmallow marshmallow-sqlalchemy

export FLASK_APP=run.py
export FLASK_ENV=development
flask db upgrade
flask run
```

---

## External References

1. [Flask Official Documentation](https://flask.palletsprojects.com/) — Full API reference and user guide
2. [Flask-JWT-Extended Docs](https://flask-jwt-extended.readthedocs.io/) — JWT patterns, refresh tokens, token revocation
3. [Marshmallow Documentation](https://marshmallow.readthedocs.io/) — Serialization, validation, nested schemas

---

*← [Back to README](../README.md) · Next: [Design Principles](../05-ui-ux-design/01-design-principles.md) →*
