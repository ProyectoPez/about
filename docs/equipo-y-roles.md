# Equipo y roles — Proyecto Pez

## Quiénes somos

Equipo de 4 (casi) ingenieros en Sistemas Computacionales. Usamos IA como pan de cada día para acelerar todo lo que no requiere interacción humana.

## Miembros y ownership

| Persona | Rol primario | Frente que lidera | Email | Linear handle |
|---|---|---|---|---|
| **Mateo** | Specs, marca, organización | Specs Vinata, sitio about, pitch deck, decisión de wedge ProyectoR, infraestructura del equipo | mateo.garl2525@gmail.com | mateo.garl2525 |
| **Luis Alberto** | Dev lead Vinata | Implementación Vinata end-to-end, go-live, capacitación técnica | luisal.gonzaleze@gmail.com | luisal.gonzaleze |
| **Jero** | Cliente-facing / field | Entrevistas con clientes, pipeline de prospectos, capacitación on-site, foto/video | jerosantamaria@live.com | jerosantamaria |
| **Frankie** | Research & data | Síntesis de entrevistas, análisis competitivo, verticales alternas, casos de éxito | frankd117@outlook.com | frankd117 |

> **Roles no son permanentes.** Si alguien quiere tomar tareas fuera de su frente, perfecto — solo se notifica al dueño del frente.

## Recursos

| Recurso | Dónde |
|---|---|
| Linear workspace | https://linear.app/proyecto-pez (team key: `PEZ`) |
| GitHub org | https://github.com/ProyectoPez |
| Repo `about` (público) | https://github.com/ProyectoPez/about — sitio + esta documentación interna en `/docs` |
| Repo `Proyecto_Vinata` (privado) | https://github.com/ProyectoPez/Proyecto_Vinata — app Android del piloto |
| Repo `ProyectoR` (privado) | https://github.com/ProyectoPez/ProyectoR — sistema modular de gestión |

## Frente por frente

### Vinata (Luis lead)
- Cliente real ya identificado.
- Objetivo: app Android offline en mostrador, dueño y empleado capacitados, sistema en producción para 10-may.
- Materializa nuestro primer caso de éxito.

### ProyectoR (Mateo + Luis lead técnico, Jero y Frankie en discovery)
- Antes del 26-abr: hipótesis. No se construye nada definitivo hasta validar el wedge en Chapu.
- Después del 26-abr: construcción agresiva en Sprints 0–3 hasta tener producto instalable en piloto real para 31-may.

### Ops / marca / pipeline (Mateo + Frankie + Jero)
- Sitio about + pitch deck listos para semana 2.
- 3 prospectos contactados para semana 4.
- Caso de éxito Vinata publicado para semana 4-5.

### Research (Frankie lead)
- Síntesis de Chapu como input crítico para todo el equipo (semana 1).
- Análisis de verticales alternas para definir el siguiente bloque después de junio (semana 3-5).
- Datos de operación previa de Frankie integrados al producto ProyectoR (semana 4-5).

## Canales de coordinación

Ver [discord-estructura.md](discord-estructura.md) para detalle. Resumen rápido:

| Canal Discord | Para qué |
|---|---|
| `#anuncios` | Decisiones y cambios importantes |
| `#general` | Standup async, chat libre |
| `#vinata` | Todo lo del piloto Vinata |
| `#proyector` | Discusión técnica + entrevistas Chapu |
| `#ops` | Sitio about, pitch deck, prospectos |
| `#research` | Frankie publica hallazgos |
| `#linear` | Webhook automático Linear |
| `#github` | Webhook automático GitHub (PRs, commits) |

## Estándar de trabajo

- Toda decisión vive en un issue de Linear. Si no hay issue, no existe.
- Convención de issues está en [convencion-issues.md](convencion-issues.md).
- Branch format: `feature/PEZ-X-titulo` (autollenado por Linear).
- Standup async cada mañana en `#general`.
- Bloqueos > 24h se escalan a `#anuncios` con mención.
