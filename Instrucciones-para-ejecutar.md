## **1. Prerrequisitos generales**

* Antes de ejecutar el proyecto, asegúrate de tener instalado:

* Python 3.11 o 3.12

* Node.js (versión LTS recomendada) y npm

* Acceso a:

* Credenciales de Supabase (URL y API key)

* Una cuenta y API key de OpenAI (para el agente de leads)

* Opcional pero recomendado:

* Git

* Un editor como VS Code

***

## **2. Ejecución del Backend (FastAPI)**

Ruta del proyecto backend (según tu ZIP):
BakendApi_reto3/

### 2.1. Crear y activar entorno virtual

En consola, ubícate en la carpeta del backend:

* cd BakendApi_reto3

Crea un entorno virtual:

* python -m venv .venv


### Actívalo:

En Windows (CMD/PowerShell):

* .venv\Scripts\activate


### En macOS / Linux:

* source .venv/bin/activate

---------------------------------------------------------------------------

### 2.2. Instalar dependencias

Dentro del entorno virtual:

* pip install -r requirements.txt


Esto instalará, entre otras:

* fastapi

* uvicorn[standard]

* supabase==2.6.0

* python-jose, passlib, langchain, langchain-openai, openai, etc.

-----------------------------------------------------------------------------------

### 2.3. Configurar variables de entorno (.env)

En la raíz de BakendApi_reto3, crea un archivo .env con al menos:

# Seguridad y JWT
SECRET_KEY=tu_clave_super_secreta
ACCESS_TOKEN_EXPIRE_MINUTES=1440
JWT_ALGORITHM=HS256

# Supabase
SUPABASE_URL=https://tuproyecto.supabase.co
SUPABASE_KEY=tu_api_key_de_supabase
SUPABASE_BUCKET=posts

# LLM (OpenAI)
OPENAI_API_KEY=tu_api_key_de_openai
LLM_MODEL=gpt-4o-mini
LLM_TEMPERATURE=0.2


Ajusta los valores según tus credenciales reales.

-------------------------------------------------------------------

## 2.4. Levantar el servidor FastAPI

Con el entorno virtual activado y el .env configurado, ejecuta:

uvicorn main:app --reload --host 0.0.0.0 --port 8000

***
