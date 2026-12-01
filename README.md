# LPF · Simulador de torneos de fútbol

Proyecto personal para registrar partidos simulados y consultar tablas de posiciones en una interfaz web local. **Los resultados y datos iniciales son de demostración; no representan competiciones en vivo.**

## Qué hace

- Muestra torneos y partidos, permite cargar resultados y actualiza estadísticas.
- Incluye búsqueda de equipos y favoritos.
- Persiste los datos en SQLite y sirve el frontend desde Express.

**Tecnologías:** Node.js, Express, SQLite (`better-sqlite3`), JavaScript, HTML y CSS.

## Ejecutar en local

Necesitás Node.js y npm. Desde la raíz del repositorio:

```bash
npm install
npm run init-db
npm start
```

Abrí [http://localhost:3000](http://localhost:3000). Para desarrollar con reinicio automático, usá `npm run dev` en lugar de `npm start`. La base local se crea en `database/app.db` y no se sube a GitHub.

**Atención:** `npm run init-db` vuelve a cargar partidos de ejemplo si lo ejecutás otra vez sobre la misma base. La ruta `POST /api/reset` borra partidos y estadísticas. Probá estas funciones únicamente con datos de demostración.

## Estructura

| Carpeta | Contenido |
| --- | --- |
| `backend/` | API Express, rutas, lógica de torneo y acceso a SQLite |
| `frontend/` | Interfaz web estática |
| `scripts/` | Creación de tablas y carga inicial de datos |

## Estado

Prototipo personal. Está pensado para uso local y todavía requiere revisión de validaciones y seguridad antes de publicarse como servicio para terceros.
