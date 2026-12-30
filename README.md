# Hola, soy Diego Rodríguez

**Fullstack Developer con foco en IA.** Python, FastAPI y React, con 4+ años construyendo productos web y mobile.
Vivo en Córdoba, Argentina, y estoy abierto a trabajo remoto.

*Fullstack Developer focused on AI. Python, FastAPI and React. Based in Córdoba, Argentina. Open to remote roles.*

**[Ver mi portafolio](https://portfolio.diegonr1791.workers.dev)** | [LinkedIn](https://linkedin.com/in/diego-rodriguez1791)

## En qué estoy trabajando

- **PHR**, un sistema de historia clínica personal con un pipeline de IA que convierte informes de laboratorio, en PDF o foto, en datos estructurados y comparables en el tiempo.
  - **Extrae**: Gemini procesa el documento, separa cada resultado en nombre, valor, unidad y referencia, y devuelve un JSON validado contra un esquema fijo.
  - **Transforma**: el backend convierte los textos en números, normaliza unidades y rangos, y asocia cada análisis con un catálogo propio.
  - **Valida**: contrasta los valores con el texto del PDF y marca faltantes, duplicados y datos ambiguos.
  - **Devuelve**: resultados listos para revisar junto al original. Lo que la persona confirma alimenta los gráficos de evolución.
  - [PHR-Back](https://github.com/Diegonr1791/PHR-Back): API en Python con FastAPI y PostgreSQL.
  - [PHR-Front](https://github.com/Diegonr1791/PHR-Front): web en React 19 y TypeScript.
  - **AI Engineering**: LLMs, RAG, IA agéntica y agentes.
- **[Nordico SGS](https://github.com/Diegonr1791/nordico-sgs)**, un sistema de gestión de stock y costos para un comercio de reventa: costeo por promedio ponderado en pesos y dólares, trazabilidad de cada movimiento y precios sugeridos por margen. API en Python (FastAPI) y web en React y TypeScript.

## Stack

**Python** (lo que más uso hoy)
- FastAPI, Uvicorn, SQLAlchemy 2 (async), asyncpg, Alembic
- Pydantic y pydantic-settings, httpx, pypdf
- Auth: bcrypt, PyJWT, Google Sign-In (google-auth)
- Almacenamiento: boto3 sobre Cloudflare R2 (API compatible con S3)
- Calidad: Ruff, mypy en modo estricto, uv

**IA**
- APIs de IA con salidas estructuradas (JSON de esquema fijo)
- Pipelines de documentos: extracción, normalización y validación de datos, con revisión humana
- LLMs, RAG, agentes e IA agéntica

**Testing**
- Python: pytest, pytest-asyncio
- Frontend: Jest, Vitest, Testing Library
- Calidad de código: SonarQube

**CI/CD**
- GitHub Actions: integración continua en mis proyectos
- Despliegue automático a Render y Cloudflare Workers cuando la CI está en verde, con ramas develop (pruebas) y main (producción)
- Smoke test después de cada despliegue, backups nocturnos y prueba mensual de restauración
- Docker

**Frontend y mobile**
- React, React Native, Expo, Next.js, TypeScript, Redux, Tailwind CSS
- Vite, TanStack Query

**Backend con Node y .NET**
- Node.js, Nest.js, REST, Swagger
- .NET, Razor

**Datos y herramientas**
- PostgreSQL, Firebase
- Git, GitHub, Jira, Scrum, Kanban

## Contacto

- Portafolio: [portfolio.diegonr1791.workers.dev](https://portfolio.diegonr1791.workers.dev)
- LinkedIn: [linkedin.com/in/diego-rodriguez1791](https://linkedin.com/in/diego-rodriguez1791)
- Email: diegonr.dev@gmail.com
