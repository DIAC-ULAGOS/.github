# Cómo trabajamos en DIAC-ULAGOS

Esta guía explica cómo pasa una tarea desde el tablero hasta producción. Vale para todos los repositorios de la organización. Lo propio de cada sistema (base de datos, convenciones de código, permisos) está en el `CLAUDE.md` o el `README.md` de su repositorio: léelo antes de tu primer cambio en ese proyecto.

Si algo de esta guía no se entiende o no calza con la práctica, avisa: la guía se corrige como cualquier otro código, con un PR.

## Resumen en una línea

**Issue asignado → rama → commits → pull request → revisión → squash merge → Hecho.**

Nada entra a `main` sin pasar por un pull request, salvo un arreglo mínimo y urgente que se haya conversado antes.

## 1. El tablero

Todo el trabajo vive en el proyecto **DIAC Desarrollo** (pestaña *Projects* de la organización). Cada tarjeta es un issue.

| Estado | Significa |
|---|---|
| **Backlog** | Está anotado, pero todavía no se decide cuándo hacerlo. |
| **Por hacer** | Priorizado y con responsable. Se puede empezar. |
| **En curso** | Alguien está trabajando en él (tiene rama). |
| **En revisión** | Tiene un PR abierto esperando revisión. |
| **Hecho** | El PR se integró y el issue se cerró. Pasa solo. |

Vistas útiles: **Mis tareas** (lo que tienes asignado), **Tablero** (todo el equipo) y **Cronograma** (fechas límite).

Campos de cada tarjeta:
- **Prioridad**: Alta, Media o Baja.
- **Esfuerzo**: S (horas), M (uno o dos días), L (más; conviene dividirlo en sub-issues).
- **Fecha límite**: solo si de verdad hay una.

## 2. Tomar un issue

1. Abre tu issue desde **Mis tareas** y léelo completo, incluidos los comentarios.
2. Si tiene una sección **"Por confirmar"** o algo no está claro, pregunta **en el mismo issue** antes de escribir código. Así la respuesta queda registrada para todos.
3. Muévelo a **En curso**.

Si un issue es grande, se divide en **sub-issues** (uno por entrega revisable). Cada sub-issue se trabaja como un issue normal.

## 3. Crear la rama

Siempre desde `main` actualizado:

```bash
git checkout main
git pull
git checkout -b feat/14-actividades-establecimientos
```

Formato: `<tipo>/<número del issue>-<descripción-corta>`, en minúsculas y con guiones.

| Tipo | Cuándo |
|---|---|
| `feat` | Funcionalidad o módulo nuevo |
| `fix` | Corrección de un error |
| `refactor` | Cambio interno sin cambiar el comportamiento |
| `style` | Solo visual o CSS |
| `docs` | Documentación |
| `chore` | Dependencias, configuración, imágenes |

## 4. Hacer commits

Haz commits chicos y frecuentes; no hace falta que queden perfectos. Al integrar se hace *squash* y en `main` queda un solo commit con el título del PR.

Igual, procura un formato ordenado ([Conventional Commits](https://www.conventionalcommits.org/es/)):

```
tipo(alcance): descripcion en infinitivo
```

- **En infinitivo** ("agregar", "corregir", "mostrar"), nunca en pasado ("se agregó").
- En español, minúsculas, **sin tildes** y sin punto final.
- El **alcance** es el módulo o la parte del sistema que tocas.

Ejemplos:

```
feat(directorio_contactos): agregar carga masiva desde excel
fix(asistencia_programas): corregir conteo de ausentes
docs(core): documentar variables de entorno
```

Nunca subas archivos `.env`, contraseñas, tokens ni respaldos de base de datos.

## 5. Abrir el pull request

```bash
git push -u origin feat/14-actividades-establecimientos
```

Luego abre el PR hacia `main` (GitHub te muestra el botón al subir la rama).

- **Título**: en formato Conventional Commits, porque será el mensaje del commit final. Ejemplo: `feat(actividades_establecimientos): agregar modulo de actividades`.
- **Cuerpo**: completa la plantilla (qué cambia, cómo lo probaste, cambios en la base de datos) y termina con `Closes #14` para que el issue se cierre solo al integrar.
- Mueve la tarjeta a **En revisión** y pide revisión.

¿Quieres mostrar avances antes de terminar? Abre el PR como **borrador** (*Draft*). Es una buena forma de pedir ayuda a mitad de camino.

## 6. La revisión

- La revisión no es un examen: es la conversación donde todos aprendemos. Un PR con varios comentarios es lo normal.
- Responde cada comentario: arréglalo con un nuevo commit en la misma rama o explica por qué lo dejarías así.
- No hagas `force push` sobre una rama que ya está en revisión; agrega commits.
- Si la revisión se demora, avisa. No te quedes esperando en silencio.

## 7. Integrar

Quien revisa integra el PR con **Squash and merge** y borra la rama. La tarjeta pasa sola a **Hecho** y el issue se cierra.

Después, en tu equipo:

```bash
git checkout main
git pull
git branch -d feat/14-actividades-establecimientos
```

## Trabajar desde VS Code (recomendado)

La extensión **GitHub Pull Requests** (de GitHub) permite hacer casi todo el flujo sin la terminal:

- Ver tus issues asignados y crear la rama desde el issue (botón *Start working on issue*).
- Abrir el PR, ver los comentarios de la revisión y responderlos en el mismo editor.

## ¿Dudas?

Pregunta en el issue o en el PR. Si no sabes por dónde empezar, busca los issues con la etiqueta `good first issue`.
