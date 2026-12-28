# Definition of Ready (DoR) y Definition of Done (DoD) — CriptoRadar

> **Propósito:** Definir reglas claras y realistas para que todo el equipo (4 personas) sepa cuándo una historia está lista para empezar y cuándo una tarea o historia se puede dar por terminada.
> **Estado:** Borrador para aprobación del equipo (Sprint 0).

---

## 1. Definition of Ready (DoR)

Una **Historia de usuario (`H1.x`, `H2.x`...)** solo puede pasar de **`Backlog`** a **`Sprint Backlog`** (o iniciarse) cuando cumple todos estos puntos:

- [ ] **Descripción clara:** redactada con el formato *Como [rol], quiero [qué] para [beneficio]* (o descripción equivalente sin ambigüedades).
- [ ] **Criterios de aceptación definidos:** al menos 2–3 puntos verificables que indiquen cómo se comprobará que la historia funciona.
- [ ] **Estimación acordada:** puntos de historia asignados en la tarjeta padre (no duplicados en las subtareas).
- [ ] **Tamaño manejable:** cabe dentro de un sprint; si es muy grande, se divide en historias más pequeñas o en tareas (`Hx.y.z`).
- [ ] **Dependencias identificadas:** se sabe si depende de otra historia, credencial, API o decisión previa (y no está bloqueada).
- [ ] **Etiquetas básicas asignadas:** `Sprint`, `Historia`, prioridad (`must`, etc.) y área/rol.

---

## 2. Definition of Done (DoD)

### A. Para una **Tarea (`Hx.y.z`)**
Una tarea solo pasa a **`Hecho`** cuando cumple:

- [ ] **Objetivo cumplido:** resuelve lo indicado en el título/descripción de la tarea y respeta su historia padre.
- [ ] **Revisión por Pull Request (PR):**
  - Rama creada desde `develop` con el ID de la tarea (ej. `feature/H1.1.2-estructura-carpetas`).
  - PR abierta hacia `develop` usando la plantilla `.github/pull_request_template.md`, con el ID en el título y enlace a la tarjeta de Trello.
  - Al menos **1 aprobación** de otro miembro del equipo y fusión realizada sin conflictos.
- [ ] **Seguridad y limpieza:** no se suben claves API, contraseñas ni archivos `.env` (solo `.env.example` si aplica).
- [ ] **Reproducibilidad:** si se añaden o actualizan librerías, `requirements.txt` está actualizado.
- [ ] **Verificación local:** el código, notebook, SQL o documento se ha ejecutado/revisado en local sin errores.
- [ ] **Trazabilidad en Trello:** la tarjeta tiene el enlace al PR (vía Power-Up de GitHub o enlace directo) y el estado actualizado.

### B. Para una **Historia de usuario (`Hx.y`)**
Una historia padre solo pasa a **`Hecho`** cuando cumple:

- [ ] **Todas sus tareas están en `Hecho`** (y todos los ítems de su checklist están completados).
- [ ] **Criterios de aceptación validados** por el Product Owner o por el resto del equipo en la revisión.
- [ ] **Documentación mínima al día:** si la historia cambia la instalación, el esquema de datos o la estructura del proyecto, el `README.md` o `docs/` refleja el cambio.
- [ ] **Integrado en `develop`** y listo para demostrarse en la Sprint Review.

---

## 3. Reglas rápidas del tablero (Equipo de 4)

- **Límite de trabajo en curso (WIP):** máximo **1–2 tareas en `En curso`** por persona (para evitar atascos en `En revisión`).
- **Propiedad:** cada tarea en `En curso` tiene **1 único responsable** asignado en Trello.
- **Revisión rápida:** las PRs abiertas deberían revisarse idealmente en menos de **24 horas** para no bloquear al resto.