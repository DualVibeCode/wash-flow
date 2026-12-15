# WashFlow

Sistema de gestión para lavaderos de carros: registro de servicios, órdenes, pagos y cierre de caja. Pensado para usarse principalmente desde el celular.

> **Estado:** en desarrollo, Semana 1 (cimientos y contrato). Todavía no hay una versión usable.

## Objetivo

Reemplazar el control manual de un lavadero por una herramienta simple y rápida que permita:

- Registrar el ingreso de un vehículo y los servicios que se le hacen.
- Ver las órdenes del día y su estado.
- Asignar empleados a cada orden.
- Registrar pagos.
- Hacer el cierre de caja diario.

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Backend | Java con Spring Boot |
| Base de datos | PostgreSQL |
| Interfaz | Aplicación web pensada para celular (*mobile-first*); tecnología por confirmar |
| Control de versiones | Git y GitHub (organización DualVibeCode) |
| Gestión del trabajo | GitHub Issues y GitHub Projects |

## Estructura del repositorio

Este es un **monorepo**: backend, interfaz y documentación viven en el mismo repositorio.

```
wash-flow/
├── backend/    API en Spring Boot
├── frontend/   Interfaz web (mobile-first)
├── docs/       Contrato de la API, modelo de datos, bocetos y acuerdos
└── README.md
```

> Las carpetas se irán creando a medida que avance la Semana 1.

## Modelo de datos (en diseño)

Entidades previstas:

- **Clientes**
- **Vehículos** (la placa identifica al vehículo)
- **Servicios** (catálogo y precios)
- **Órdenes** y su detalle de servicios
- **Empleados**
- **Pagos**

El diagrama entidad-relación se guardará en `docs/`.

## Cómo trabajamos

### Tablero

El trabajo se organiza en el proyecto **WashFlow – Tablero** (GitHub Projects), con estas columnas:

| Columna | Significado |
|---|---|
| **Backlog** | Pendiente, aún sin planificar |
| **Esta semana** | Compromiso de la semana actual |
| **En progreso** | Alguien lo está haciendo ahora |
| **En revisión** | Hay un Pull Request esperando revisión |
| **Hecho** | Terminado y fusionado |

Cada tarjeta es un *issue* del repositorio. Si el trabajo no está en el tablero, no existe.

Automatizaciones activas:

- Los issues y PR nuevos entran solos al **Backlog**.
- Al cerrar un issue o fusionar un PR, la tarjeta pasa a **Hecho**.
- Al enlazar un PR a un issue, la tarjeta pasa a **En revisión**.

### Etiquetas

| Grupo | Etiquetas |
|---|---|
| Área | `backend`, `frontend`, `diseño`, `docs`, `infra` |
| Tipo | `historia`, `feature`, `bug`, `tarea`, `investigación` |
| Prioridad | `prioridad: alta`, `prioridad: media`, `prioridad: baja` |
| Estado | `bloqueado` |

### Ramas y Pull Requests

> Propuesta inicial, pendiente de confirmar en la tarjeta de reglas de la Semana 1.

- `main` es la rama estable y está protegida: nada se sube directo.
- Cada tarea se trabaja en su propia rama: `feature/nombre-corto`, `fix/nombre-corto`, `docs/nombre-corto`.
- Todo cambio entra por Pull Request.
- Cada PR lo revisa la otra persona antes de fusionarse.
- Los PR son pequeños (que se puedan revisar en 10 a 15 minutos).
- Cada PR menciona su issue en la descripción (por ejemplo, `Closes #4`).
- Quien abre el PR resuelve los conflictos.

### Definición de "Hecho"

Una tarjeta se considera terminada cuando:

- [ ] Cumple todos sus criterios de aceptación.
- [ ] Su PR fue revisado y aprobado por la otra persona.
- [ ] Está fusionado en `main`.
- [ ] Funciona en local.
- [ ] La documentación afectada está actualizada.

### Rutina semanal

- **Lunes (15 min):** planear la semana y repartir tarjetas.
- **Miércoles (15 min):** revisar bloqueos.
- **Viernes (15 a 20 min):** revisar qué se terminó, qué no y por qué.

## Plan de trabajo

El proyecto avanza por semanas, con tareas definidas por separado para cada integrante y varias hechas en conjunto.

### Semana 1: Cimientos y contrato

**Ya hecho**

- [x] Repositorio creado en la organización.
- [x] Tablero con columnas, etiquetas y automatizaciones.

**En curso**

| Quién | Tareas |
|---|---|
| Juntos | Reglas de ramas y PR · Historias de usuario (máx. 10) · Contrato de la API |
| Backend | Modelo de datos · Diagrama entidad-relación · Proyecto Spring Boot · Conexión a PostgreSQL |
| Frontend y diseño | Estructura base de la interfaz · Diseño base · Bocetos de *Registrar servicio*, *Lista de órdenes* y *Cierre de caja* |

**Entregable de la semana:** backend e interfaz corriendo en local y contrato de la API aprobado por ambos.

### Semanas siguientes

Se definirán al cerrar la Semana 1, según las historias de usuario priorizadas.

## Cómo ejecutar el proyecto

> Pendiente: se completará cuando existan el backend y la interfaz.

### Backend

_Por documentar (requisitos, configuración de la base de datos y cómo arrancarlo)._

### Frontend

_Por documentar._

## Documentación

Dentro de `docs/` se irá guardando:

- Contrato de la API
- Diagrama del modelo de datos
- Historias de usuario
- Bocetos de las pantallas
- Acuerdos de trabajo (ramas, PR, definición de "Hecho")

## Equipo

Proyecto desarrollado por dos personas, con trabajo repartido entre backend y frontend.
