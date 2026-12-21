# CLAUDE.md — awesome-castilla-y-leon

## Project Overview

Curated list of awesome resources about Castilla y León, Spain.

- **Repo:** [GeiserX/awesome-castilla-y-leon](https://github.com/GeiserX/awesome-castilla-y-leon)
- **License:** CC0-1.0

## Mínimo para entrar: rechazo directo

La lista recoge software con recorrido. Se cierra una PR de alta sin más revisión si, el día en que se abre, el repositorio cumple **cualquiera** de estas condiciones.

- Tiene **menos de 5 estrellas**.
- Tiene **menos de 3 meses**. Cuenta la fecha del primer commit; si el autor lo movió desde otro repositorio, cuenta la del original.
- No tiene **ningún commit en la rama por defecto en los últimos 12 meses**.
- Es **un volcado**: uno o dos commits del mismo día, o una copia de los datos de otra web sin el código que los genera.

El software publicado por un organismo oficial (un ministerio, una comunidad autónoma, un ayuntamiento, `ctt-gob-es`) solo está exento del mínimo de estrellas y de los 3 meses de historia. También necesita un commit en la rama por defecto en los últimos 12 meses.

Para comprobar la actividad, busca en el historial de la rama por defecto un commit fechado entre la fecha de apertura de la PR menos 12 meses y el momento de abrirla, incluidos ambos extremos. Usa la fecha del committer. Si el último commit cae fuera del plazo, revisa los anteriores antes de rechazar la propuesta. Para un alta directa, cuenta los 12 meses desde la fecha de alta hacia atrás.

```bash
gh api repos/<owner>/<repo> --jq '{estrellas: .stargazers_count, creado: .created_at}'
# Fecha del primer commit: la última página de commits, de uno en uno.
# Las dos llamadas leen el mismo SHA, así un commit nuevo no mueve la última página.
# Para con error si una llamada falla, si hay más páginas sin enlace a la última o si no sale una fecha,
# en vez de leer la página 1, que tiene el commit más reciente.
# Solo lee la rama por defecto de este repositorio, ordenada por fecha de commit.
# Si el proyecto se movió, o su historia se reescribió o une varios repositorios, busca a mano el primer commit, en el original si lo hay.
(
  h=$(gh api "repos/<owner>/<repo>/commits?per_page=1" -i --jq '.[0].sha') || exit 1
  sha=$(printf '%s\n' "$h" | tail -n 1)
  n=$(printf '%s\n' "$h" | sed -n 's/.*[?&]page=\([0-9]*\)>; rel="last".*/\1/p')
  if [ -z "$n" ] && printf '%s\n' "$h" | grep -q 'rel="next"'; then
    echo "No hay enlace a la última página: no se puede saber el primer commit." >&2; exit 1
  fi
  d=$(gh api "repos/<owner>/<repo>/commits?sha=$sha&per_page=1&page=${n:-1}" --jq '.[0].commit.author.date // empty') || exit 1
  [ -n "$d" ] || { echo "No sale ninguna fecha: no se puede saber el primer commit." >&2; exit 1; }
  echo "$d"
)
```

Respuesta al cerrar, en pocas líneas y sin pedir estrella:

> Gracias por la propuesta. La cierro porque el repositorio todavía no llega al mínimo de la lista: 5 estrellas y 3 meses de historia. Lo que falta: <las estrellas, la historia o las dos cosas>. Hoy tiene <N> estrellas y su primer commit es del <fecha>. Cuando llegue al mínimo, vuelve a mandarlo y lo miro.

Si no hubo actividad en los últimos 12 meses antes de abrir la PR, indica la fecha del último commit anterior a la propuesta.

> Gracias por la propuesta. La cierro porque cuando abriste la PR el <fecha> no había ningún commit en la rama por defecto en los últimos 12 meses. El último hasta entonces era del <fecha>. Si el proyecto ya cumple el mínimo, vuelve a mandarlo y lo miro.

Si el motivo es que copia los datos de otro sitio sin el código que los genera, dilo en su lugar:

> Gracias por la propuesta. La cierro porque el repositorio es una copia de datos publicados en otro sitio, sin el código que los genera, y la lista no recoge copias de datos sin ese código. Si publicas ese código, vuelve a mandarlo y lo miro.

Si el motivo es que toda su historia son uno o dos commits del mismo día:

> Gracias por la propuesta. La cierro porque toda la historia del repositorio son uno o dos commits del mismo día, y la lista solo recoge proyectos con algo de recorrido. Cuando tenga más historia, vuelve a mandarlo y lo miro.

## Verificación antes de añadir

Si pasa el mínimo, comprobar:

- **Existe y es público**: el enlace de GitHub funciona y el repo no es privado.
- **No está archivado ni en solo lectura**: si lo está, la PR se cierra sin añadirlo a ningún sitio; `DELETED.md` solo recoge lo que estuvo en la lista.
- **Funciona hoy**: si **consume un servicio** (una API, una sede electrónica, una web que raspa), sigue haciéndolo. Si **no consume ninguno** (un validador, un formato, un dataset), su lógica o sus datos siguen siendo correctos. Antes de fusionar, se ejecuta o se coteja con la fuente oficial.
- **No es un duplicado**: cruzar con `README.md` y `DELETED.md`. Si ya hay una entrada mantenida que hace lo mismo, la nueva tiene que aportar algo más.
- **Calidad mínima**: tiene documentación (README) y no es un repositorio vacío o de pruebas.
- **La descripción es fiel**: el lenguaje, el alcance y las etiquetas de servicio coinciden con lo que hace el repositorio.

## Permanencia: qué se queda y qué se retira

Para quedarse hace falta un commit en la rama por defecto en los últimos 12 meses, salvo en los dos casos que se indican abajo. Nada se retira sin que Sergio lo apruebe.

- **Archivado, en solo lectura o desaparecido**: se retira siempre.
- **Roto**: se retira, tenga la edad que tenga. Hay que enseñar el fallo: ejecutar el proyecto, comprobar que el servicio que consume ya no responde como espera o, si es un dataset, cotejar sus datos con la fuente oficial y señalar dónde no coinciden.
- **Sustituido**: si otra entrada mantenida de la lista hace lo mismo, la vieja se retira. Va a `DELETED.md` con el enlace a la que la sustituye.
- **Sirve a un sistema retirado**: se retira aunque sea oficial.
- **Sin commits en la rama por defecto en los últimos 12 meses**. Se retira. Mira la fecha del último commit de esa rama porque las ramas de bots pueden actualizar `pushed_at`. Las dos únicas excepciones se aplican cuando no se da ninguno de los casos anteriores.
  - Lo publica un **organismo oficial** y sigue dando soporte a un sistema en servicio.
  - Tiene **uso extendido** (unas 100 estrellas o más, o descargas o dependientes reales en su registro de paquetes), se ha comprobado que funciona hoy y ninguna entrada mantenida de la lista hace lo mismo. Para comprobarlo, ejecútalo o contrástalo con el servicio o los datos que utiliza.

Busca un sucesor mantenido antes de retirar una entrada por inactividad. Si cumple el mínimo para entrar, sustitúyela y enlaza el sucesor en `DELETED.md`. Justifica en la PR cada excepción que mantengas. En caso de duda, retira la entrada.

La revisión es trimestral. Lista las entradas archivadas y las que no tienen ningún commit en la rama por defecto en los últimos 12 meses. Revisa cada una con estos criterios y enseña la tabla con la propuesta a Sergio antes de mover nada a `DELETED.md`. Si una entrada está rota, sirve a un sistema retirado o tiene un sustituto mantenido en la lista, propón retirarla en cuanto lo detectes.

## Respuesta a quien abre una PR

Quien añade su proyecto a la lista quiere que se vea. Cuantas más estrellas tiene awesome-castilla-y-leon, más arriba sale en GitHub y más gente llega a cada entrada, así que darle una estrella también beneficia a quien contribuye. Toda respuesta a una PR de otra persona lo aprovecha:

- **Antes de responder, comprueba si ya le ha dado una estrella:**
  ```bash
  gh api --paginate repos/GeiserX/awesome-castilla-y-leon/stargazers --jq '.[].login' | grep -qix '<login>' && echo "ya tiene estrella"
  ```
  Si no sale nada (o `gh` falla), usa la frase condicional «si no le has dado ya una estrella».
- **PR fusionada:** da las gracias e invita a dar la estrella explicando qué gana con ello. Si ya la tiene, agradécela en vez de pedirla.
  > ¡Gracias, ya está en la lista! Si no le has dado ya una estrella ⭐ a awesome-castilla-y-leon, te animo a hacerlo: cuantas más estrellas tiene la lista, más arriba sale en GitHub y más gente descubre tu proyecto.
- **PR cerrada por no llegar al mínimo:** usa la respuesta de «Mínimo para entrar». No hace falta revisar el código ni los datos.
- **PR cerrada sin fusionar:** no se pide estrella por defecto, porque es pedir algo a cambio de un no. Solo se pide cuando le beneficia de verdad: la entrada pasa a otra de nuestras listas, o le invitas a volver cuando el proyecto cumpla los criterios.
- Responde en el idioma en que escribió el autor (castellano por defecto), tuteando y en pocas líneas.

---

*Generated by [LynxPrompt](https://lynxprompt.com) CLI*

<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:6cd5cc61 -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or markdown TODO lists
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files

**Architecture in one line:** issues live in a local Dolt DB; sync uses `refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/SYNC_CONCEPTS.md for details and anti-patterns.

## Agent Context Profiles

The managed Beads block is task-tracking guidance, not permission to override repository, user, or orchestrator instructions.

- **Conservative (default)**: Use `bd` for task tracking. Do not run git commits, git pushes, or Dolt remote sync unless explicitly asked. At handoff, report changed files, validation, and suggested next commands.
- **Minimal**: Keep tool instruction files as pointers to `bd prime`; use the same conservative git policy unless active instructions say otherwise.
- **Team-maintainer**: Only when the repository explicitly opts in, agents may close beads, run quality gates, commit, and push as part of session close. A current "do not commit" or "do not push" instruction still wins.

## Session Completion

This protocol applies when ending a Beads implementation workflow. It is subordinate to explicit user, repository, and orchestrator instructions.

1. **File issues for remaining work** - Create beads for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **Handle git/sync by active profile**:
   ```bash
   # Conservative/minimal/default: report status and proposed commands; wait for approval.
   git status

   # Team-maintainer opt-in only, unless current instructions forbid it:
   git pull --rebase
   git push
   git status
   ```
5. **Hand off** - Summarize changes, validation, issue status, and any blocked sync/commit/push step

**Critical rules:**
- Explicit user or orchestrator instructions override this Beads block.
- Do not commit or push without clear authority from the active profile or the current user request.
- If a required sync or push is blocked, stop and report the exact command and error.
<!-- END BEADS INTEGRATION -->

## Where the tracker syncs

This repo is public, so its tracker syncs only to the private remote named by `sync.remote` in `.beads/config.yaml`. The block above says sync uses "your git remote". Here that never means this GitHub repo. Don't add it as a Dolt remote and don't push `refs/dolt/*` to it.
