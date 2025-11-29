**## Dependencias principales**

[tool.poetry.dependencies]

python = "^3.12"

fastapi = "^0.115.6"

uvicorn = {extras = ["standard"], version = "^0.32.1"}

pydantic-settings = "^2.7.0"

sqlalchemy = "^2.0.36"

aiosqlite = "^0.20.0"

email-validator = "^2.2.0"

python-jose = "^3.3.0"

passlib = {extras = ["bcrypt"], version = "^1.7.4"}

----------------------------------------------------

**## Dependencias de desarrollo**

[tool.poetry.group.dev.dependencies]

ruff = "^0.8.4"

pyright = "^1.1.393"