# AGENTS.md — ai-opportunity-hunter

> 📜 **Primero lee [`REGLAS_ECOSISTEMA.md`](REGLAS_ECOSISTEMA.md)**: reglas obligatorias de TODOS los proyectos de Johan (gitflow, pruebas antes de subir, puertos libres antes de arrancar, multitenant, bots que no pierden chats, secretos). Lo de abajo es propio de este proyecto.

## Propio de este proyecto

**Qué es:** busca vacantes en varios portales, las califica con IA según el perfil y avisa por Telegram.

**Estructura**

| Ruta | Qué hace |
|---|---|
| `main.py` | Entrada. `--ai` agrega el análisis con IA y `--notify` avisa por Telegram |
| `backend/scrapers/` | Lee cada portal |
| `backend/ai/` | Califica la vacante contra el perfil |
| `backend/database/` | Modelos y consultas (SQLAlchemy async, PostgreSQL) |
| `backend/pipeline/` | Une los pasos |
| `backend/application/` | Postulaciones |
| `backend/profile_updater/`, `backend/auth/`, `backend/captcha/` | Perfiles, sesiones y verificaciones de los portales |
| `backend/telegram/` | Avisos |
| `tests/` | Pruebas |
| `docs/` | Requisitos e instalación (`docs/REQUIREMENTS.md`, `docs/SETUP.md`) |

**Stack:** Python, Playwright, FastAPI, SQLAlchemy, PostgreSQL.

**Cómo probar:** `pip install -r requirements-dev.txt` y luego `pytest`. Las pruebas no usan IA real ni entran a portales.

**Reglas propias**

1. **Ninguna postulación sale sin el sí de Johan**, vacante por vacante.
2. Contraseñas y sesiones de los portales solo en `.env`; nunca en el repo ni en los logs.
3. Las verificaciones "no soy un robot" las resuelve Johan, no el agente.

**Puertos:** ninguno fijo. Si se levanta la API, registrar antes el puerto en `saas-bot/config/ports.json`.
