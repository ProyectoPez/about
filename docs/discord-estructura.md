# Discord — estructura propuesta

## Servidor

Nombre sugerido: **Proyecto Pez**

## Canales de texto

| Canal | Para qué |
|---|---|
| `#anuncios` | Solo decisiones / cambios importantes. Pinear convención de issues, ownership, hitos |
| `#general` | Standup async (qué hice ayer / qué hago hoy / en qué estoy bloqueado) + chat libre |
| `#vinata` | Todo lo del piloto Vinata. Lead: Luis |
| `#proyector` | Discusión técnica + entrevistas Chapu |
| `#ops` | Sitio about, pitch deck, prospectos, marca |
| `#research` | Frankie publica hallazgos. Cross-post a `#proyector` o `#ops` cuando sea relevante |
| `#linear` | Webhook automático de Linear (cambios de estado de issues, comentarios) |
| `#github` | Webhook automático de GitHub (PRs, commits con identificador PEZ-X) |
| `#random` | Off-topic |

## Canales de voz

| Canal | Para qué |
|---|---|
| `Trabajo` | Siempre abierto para coworking. Quien quiera entrar a hacer foco con compañía |
| `Reuniones` | 1:1s, reviews, sesiones de decisión |

## Convenciones de canal

- **No discutir decisiones serias en `#general`.** Si una conversación se vuelve técnica o estratégica, se mueve a su canal correspondiente y se hace un resumen + decisión final en `#anuncios`.
- **Cada issue de Linear que se mueva a "In Progress" se anuncia en su canal correspondiente** (`#vinata`, `#proyector`, `#ops`).
- **Las decisiones cierran con un mensaje en `#anuncios`** linkeando el issue de Linear.

## Onboarding al servidor

Cuando alguien se une:
1. Se le pinea el mensaje de ownership (definido en PEZ-7).
2. Se le pinea la convención de issues (definida en PEZ-6).
3. Se le pinea el plan Q2 ([plan-q2-2026.md](plan-q2-2026.md)) para que tenga contexto del bloque actual.
