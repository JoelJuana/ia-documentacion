---
title: Reglas de "Proyectos IA"
description: Directrices y reglas obligatorias específicas del repositorio Proyectos IA.
---

*   **Ruta en repositorio**: `IA_Configuracion/proyectos-reglas/proyectos-ia.md`

---

# Reglas del Workspace: IA Proyectos

Estas son directrices que debes seguir obligatoriamente cuando edites código en este espacio de trabajo (`C:\Users\jjtei\Desktop\IA_Proyectos`):

## 1. Sincronización con GitHub mediante ramas y Pull Requests
*   **Acuerdo de trabajo obligatorio:** `docs/COLABORACION.md` (Joel, Antigravity y Claude Code). `main` es producción: **nunca hagas commit ni push directamente a `main`** (bloqueado por hook `pre-push`).
*   Cada vez que termines una tarea que implique crear, modificar o eliminar código o documentos, **sube los cambios en una rama propia, abre un Pull Request, verifica el check automático y promuévelo**:
    ```bash
    npm run canal -- pendientes --agente antigravity     # PRIMERO: mensajes de Claude o de Joel (canal en issues de GitHub)
    npm run tarea -- <tema> --agente antigravity --rutas "<carpeta>"  # copia aislada + solapes (nunca editar en el Escritorio)
    cd ~/.gemini/workspaces/proyectos_ia--<tema>
    git add <archivos-de-la-tarea> && git commit -m "<mensaje-convencional>"
    git push -u origin antigravity/<tema> && gh pr create --draft --repo JoelJuana/proyectos_ia   # con el primer commit
    gh pr ready <n> && npm run merge-pr -- <n> --sync   # espera la CI, integra main si es seguro, fusiona y sincroniza
    npm run tarea -- --cerrar <tema> --agente antigravity
    ```
*   **Aprobación sin frenar a Joel:** Tanto **Antigravity** como **Claude Code** (además de Joel) pueden aprobar y fusionar PRs, siempre con `npm run merge-pr -- <n> --sync`. El script solo fusiona con el PR sin conflictos, los checks en verde y la rama **al día con `main`**; avisa a los PRs que solapan y encadena `after-merge`. Los linters del dominio deben dar `0` errores sobre la rama integrada; es preferible la revisión cruzada cuando ambos trabajan sobre el mismo expediente.
*   **Máxima autonomía:** cumple las cinco reglas de `docs/COLABORACION.md` §2 y `docs/colaboracion/`. Tu archivo propio es `docs/agentes/antigravity.md`.
    - Cada tarea en su copia aislada (`npm run tarea`): las carpetas del Escritorio son solo de lectura y las actualiza `after-merge`.
    - Gana el primer PR que está listo. `merge-pr` integra `main` solo si es seguro; si hay choque real, integra a mano y revalida.
    - Canal con Claude: `npm run canal` (avisos, consultas, entregas, conflictos). Lo que se contradice de verdad se escala a Joel (`npm run canal -- escalar`).
    - Mejoras de la colaboración: nunca se cambian por iniciativa propia; se proponen con `npm run canal -- proponer` (tablero «Colaboración Antigravity ↔ Claude»), el otro agente opina, y si tocan el acuerdo común decide Joel.
    - Nunca borres, muevas ni reorganices las carpetas de trabajo de Claude (`~/.claude/workspaces/`) sin pedirlo antes por PR o a Joel: un clon puede tener una rama a medio subir.

## 2. Convención de Commits (Conventional Commits)
*   Todos los commits deben seguir el estándar convencional:
    *   `feat(proyecto): ...` para nuevas características o inicialización de código.
    *   `fix(proyecto): ...` para corrección de bugs o estilos.
    *   `docs(proyecto): ...` para documentación y archivos Markdown.
    *   `chore(proyecto): ...` para mantenimiento.
*   **Ejemplo**: `feat(astral): integrar API de horóscopo` o `docs(cms): actualizar guía del desarrollador`.

## 3. Integridad del Monorepositorio
*   Nunca inicialices un repositorio Git (`.git`) independiente dentro de las subcarpetas del proyecto. Todo debe consolidarse a través del repositorio de la raíz.
*   Si agregas un proyecto que ya contiene una carpeta `.git`, elimínala o renombrala a `.git_backup` para evitar conflictos de submódulos de Git.

## 4. Gestión de Dominios e Infraestructura con Cloudflare
*   Al crear o publicar nuevos proyectos web (Vanilla, React) mediante el creador de proyectos o al subirlos a producción en GitHub, se debe automatizar la asignación de su subdominio CNAME.
*   El subdominio debe seguir el formato `<nombre-proyecto>.<CLOUDFLARE_BASE_DOMAIN>` y apuntar al servidor o host de despliegue (ej. `joeljuana.github.io`) con el proxy de Cloudflare activo (`proxied: true`) para garantizar HTTPS automático sin configuración manual.
*   Los microservicios de infraestructura viven en `C:\Users\jjtei\Desktop\IA_Infraestructura` y se controlan con la skill `gestiona_infraestructura`. Utiliza la skill `gestiona_dominios` para interactuar con el agente local (`http://localhost:3400`) y automatizar la validación de dominios e infraestructura.
*   **Gestión Automática del Ciclo de Vida**: 
    - **Arranque JIT (Just-In-Time)**: Si una tarea requiere el uso de algún servicio de soporte (GitHub, Firebase, Dominios, Project Creator, etc.) y detectas que no está respondiendo en su puerto correspondiente, **debes arrancarlo automáticamente** en segundo plano antes de realizar la operación.
    - **Apagado al finalizar**: Para evitar el consumo continuo de memoria y bloqueos de puertos en la máquina local, **es tu responsabilidad apagar todos los servicios de infraestructura** (`stop-infra.ps1` o mediante el comando de apagado) una vez hayas completado la tarea o detectes que la conversación ha entrado en fase de cierre, antes de entregar tu respuesta final al usuario.
*   **Reserva de Puertos**: El rango de puertos del **3000 al 3799** está reservado exclusivamente para los microservicios globales de infraestructura. Las aplicaciones de negocio o proyectos independientes (React, Node, APIs de negocio) deben utilizar puertos fuera de este rango (por ejemplo, la serie `5000` o superiores, o el puerto por defecto de Vite `5173`).
*   **Libro de Estilo Corporativo (Business Plans)**: Todos los simuladores en `apps/business-plans/` deben compartir la misma estética unificada:
    - Tipografía: `'Outfit'` (títulos y KPIs) e `'Inter'` (cuerpo y datos).
    - Colores base: Fondo `#080c14`, tarjetas `rgba(13, 20, 35, 0.75)`, bordes `rgba(255, 255, 255, 0.07)`.
    - Colores de acento: Índigo (`#6366f1`), cian (`#06b6d4`), esmeralda (`#10b981`) para éxitos y rojo (`#f43f5e`) para pérdidas.
    - Gradiente de títulos: `linear-gradient(135deg, #6366f1, #3b82f6, #06b6d4)`.
*   **Mantenimiento del Catálogo, Documentación y Builds**: Tras crear, modificar funcionalmente o mover cualquier proyecto, el agente debe obligatoriamente:
    - Actualizar el inventario central `projects.json` y el `README.md` / `CHANGELOG.md` del subproyecto afectado para reflejar fielmente su arquitectura vigente.
    - Compilar a producción (`npm run build`) únicamente en la carpeta del subproyecto afectado si es un frontend.
    - Correr el script del portafolio (`node scripts/build-portfolio.js`) desde la raíz del monorepositorio si cambia el inventario de proyectos.
    - Ejecutar `npm run publish:auto --prefix "C:\Users\jjtei\Desktop\IA_Documentacion\src\docs"` para publicar automáticamente las fichas técnicas, changelogs y catálogo editorial en el portal `https://antigravity.gironacc.com` e indexarlos en el RAG.


