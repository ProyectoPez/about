# Convención de issues — Linear

> Draft. La versión final la cierra Mateo en PEZ-6 (semana 1). Mientras tanto, este documento sirve de referencia.

## Template de issue

Toda issue nueva debería tener esta estructura en la descripción:

```markdown
## Contexto
{2-4 líneas que respondan: por qué existe esta tarea, qué la motiva, qué problema resuelve}

## Objetivo
{Una frase que defina el resultado esperado, no el proceso}

## Sub-tareas
- [ ] paso 1 concreto
- [ ] paso 2 concreto
- [ ] paso 3 concreto

## Criterios de aceptación
- {algo verificable, no subjetivo}
- {otro algo verificable}

## Definition of done
- {qué tiene que ser cierto para cerrar el issue}
- {ejemplo: "código en main", "doc publicado en /docs", "demo grabada"}

## Colaboradores
- @persona — rol en este issue (revisor, par, consulta)

## Entregables
- {artefacto 1: dónde vive}
- {artefacto 2: dónde vive}

## Notas
{Lo que sea útil pero no encaja arriba: links, decisiones previas, riesgos}
```

## Etiquetas (existentes en el workspace)

| Etiqueta | Cuándo usar |
|---|---|
| `feature` | Construcción de nueva funcionalidad |
| `spike` | Investigación / POC / decisión técnica |
| `docs` | Especificación, documentación, runbook |
| `infra` | Setup de infraestructura, CI/CD, repos, tooling |
| `cliente` | Algo que requiere interacción con cliente o prospecto |
| `ventas` | Pipeline, outreach, demos |
| `bug` | Algo que rompió y hay que arreglar |
| `blocker` | Bloquea otras tareas — atender ya |

## Prioridades

| Valor | Nombre | Definición |
|---|---|---|
| 1 | Urgent | Tiene que pasar esta semana o se cae el plan |
| 2 | High | Tiene que pasar este sprint (1-2 semanas) |
| 3 | Medium | Importante pero hay tiempo |
| 4 | Low | Útil pero descartable si hace falta |
| 0 | None | Sin priorizar todavía |

## Buen ejemplo

> **Título:** Setup inicial React Native + SQLite en repo Vinata
>
> **Etiquetas:** `infra`
> **Prioridad:** High
>
> ```
> ## Contexto
> Necesitamos un repo base de Vinata para empezar a desarrollar el MVP. Hoy el repo
> Proyecto_Vinata tiene solo el README.
>
> ## Objetivo
> Repo Proyecto_Vinata con app React Native vacía corriendo en emulador Android,
> SQLite conectado, README de arranque.
>
> ## Sub-tareas
> - [ ] Inicializar proyecto RN con TypeScript en el repo
> - [ ] Agregar react-native-sqlite-storage o WatermelonDB
> - [ ] Verificar que app vacía corre en emulador
> - [ ] Probar query simple a SQLite
> - [ ] README con `npm install` + `npm run android`
>
> ## Criterios de aceptación
> - `npm run android` levanta la app sin errores
> - SQLite conectado verificable con un log de "DB ready" al iniciar
> - README en main, otra persona puede levantar el proyecto siguiéndolo
>
> ## Definition of done
> - PR mergeado a main
> - README probado por al menos otra persona del equipo
>
> ## Entregables
> - Repo Proyecto_Vinata corriendo
> - README en raíz del repo
> ```

## Mal ejemplo (no hacer esto)

> **Título:** "Hacer la app"
>
> **Descripción:** "Hacer la app de Vinata"
>
> Sin contexto, sin criterios, sin objetivo claro. Imposible saber cuándo se acabó.

## Branch naming

Usar el formato auto-generado por Linear: `feature/PEZ-X-titulo-en-kebab-case`.
Copiar desde Linear con el botón "Copy git branch name" en la issue.

## Mensajes de commit

Para cerrar un issue al mergear el PR, incluir en el mensaje del commit (o del PR):
- `Closes PEZ-12`
- `Fixes PEZ-12`
- `Resolves PEZ-12`

Para solo enlazar sin cerrar:
- `Ref PEZ-12`
