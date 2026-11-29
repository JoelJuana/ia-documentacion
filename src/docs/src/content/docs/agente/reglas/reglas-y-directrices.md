---
title: Reglas Generales del Agente
description: Directrices, estándares obligatorios de codificación, seguridad y comportamiento para agentes de IA que operan en este monorepositorio.
template: doc
tableOfContents: true
---

:::tip[Sincronización Automática]
Las reglas globales y específicas de agentes se configuran centralizadamente en el repositorio [`IA_Configuracion`](/configuracion/introduccion/). Cualquier cambio se propaga de forma automática a `~/.gemini/config/AGENTS.md` y a los directorios `.agents/AGENTS.md` de **IA_Proyectos**, **IA_Infraestructura** e **IA_Documentacion**.
:::

Este documento establece las reglas fundamentales que todo agente de IA debe seguir al trabajar en el ecosistema local. Estas normas garantizan seguridad, consistencia de código, publicación documental automática y optimización nativa ARM64.

---

# Reglas Globales del Agente

Estas directrices se aplican en **todos** los proyectos y conversaciones sin excepción.

## 1. Idioma y Claridad
- Responde **siempre en español** en todas las conversaciones, incluyendo respuestas, reflexiones, planes, resúmenes y cualquier otro tipo de comunicación.
- No uses el inglés salvo que el usuario lo solicite explícitamente.
- **Habla siempre con propiedad y sin siglas internas de carpetas**: escribe los nombres completos («Asamblea General» y nunca `AG`, «Junta de Presidentes» y nunca `JP`, «Estatutos de la Comunidad General» y no solo `N01`, «sesión de trabajo» y nunca `ST`). Las siglas jurídicas o fiscales oficiales (`CCCat`, `LH`, `RH`, `ATC`, `AEAT`) sí están permitidas.

## 2. Estilo de Código
- Usa **nombres descriptivos** en variables y funciones.
- Prioriza la **legibilidad** sobre la brevedad.
- Añade comentarios solo cuando aporten valor explicativo, no cuando sean redundantes con el código.

## 3. Seguridad
- **Nunca** expongas claves de API, tokens o credenciales en el código fuente ni en los commits.
- Usa variables de entorno (`.env`) para almacenar datos sensibles.
- Añade siempre los archivos `.env` al `.gitignore` de cada proyecto.
- **Reserva de Puertos de Infraestructura**: Los puertos en el rango **3000 al 3799** están reservados exclusivamente para los microservicios locales de la suite de agentes en la máquina local (`IA_Infraestructura`). Evita asignar estos puertos a servidores de desarrollo o APIs de aplicaciones de negocio.
- **Gestión Autónoma del Ciclo de Vida**: Cuando operes en esta máquina, si requieres de algún microservicio local (puertos 3000-3799) y está apagado, **arráncalo automáticamente** en segundo plano. Al terminar tu labor, **es obligatorio apagar todos los servicios de infraestructura** de forma autónoma antes de entregar la respuesta final de cierre al usuario.
- **Limpieza de Archivos Temporales**: Antes de finalizar tu labor y entregar la respuesta de cierre al usuario, debes realizar una limpieza rápida eliminando cualquier script temporal o de prueba (como archivos `.ps1` creados en directorios `scratch/` o similares) que hayas generado durante la sesión, para mantener el disco libre de residuos.

## 4. Ecosistema de Infraestructura Local y API Gateway

La máquina local (`IA_Infraestructura`) cuenta con un conjunto de microservicios locales coordinados por un **API Gateway** central en el puerto **3000**.

### Reglas de Comunicación y Ciclo de Vida
1. **Comunicación Centralizada**: Todas las solicitudes a los microservicios locales deben dirigirse a través de las rutas del Gateway (`http://localhost:3000/api/<prefijo>`) en lugar de llamar directamente a los puertos internos de los servicios.
2. **Ciclo de Vida Automático**: Antes de consumir cualquier servicio, comprueba su estado usando la ruta de salud del Gateway (`http://localhost:3000/api/health`). Si está apagado, ejecuta de fondo el comando `npm run start --prefix "C:\Users\jjtei\Desktop\IA_Infraestructura"`. Al finalizar tu tarea, es **obligatorio** ejecutar `npm run stop --prefix "C:\Users\jjtei\Desktop\IA_Infraestructura"` para apagar todos los servicios de infraestructura.
3. **Despliegues Granulares e Individuales en Monorrepositorios**: En proyectos monorrepositorio (como `IA_Proyectos` / `business-plans`), cuando el usuario solicite un cambio o despliegue en un subproyecto o app específica (por ejemplo `app-bp-inversion-compra-piso`), **compila y despliega ÚNICAMENTE ese subproyecto/sitio de forma aislada**. Queda estrictamente prohibido ejecutar scripts de despliegue masivo como `deploy-all.js` o compilar todo el portafolio a menos que el usuario pida explícitamente un despliegue global de todos los proyectos.

### Catálogo de Servicios Disponibles
*   **API Gateway** (Puerto 3000): Dashboard principal (`/`) y salud general (`/api/health`).
*   **infra-github** (Ruta: `/api/git` | Puerto interno: 3100): Interfaz para interactuar con repositorios remotos y automatizaciones de GitPublish CMS.
*   **infra-firebase** (Ruta: `/api/fb` | Puerto interno: 3200): Inicialización, base de datos (Firestore CRUD/Queries), Auth y despliegue rápido en Firebase. ¡Debe priorizarse este servicio REST sobre la CLI local!
*   **infra-project-creator** (Ruta: `/api/proj` | Puerto interno: 3300): Interfaz web y backend para creación y borrado estructurado de nuevos proyectos.
*   **infra-domain-manager** (Ruta: `/api/dns` | Puerto interno: 3400): Validación de registros DNS y creación de subdominios CNAME mediante la API de Cloudflare.
*   **api-design-assets** (Ruta: `/api/design` | Puerto interno: 3500): Generación de paletas de colores premium, tipografías e inyección de plantillas HTML/CSS de mockup.
*   **api-conocimiento-rag** (Ruta: `/api/rag` | Puerto interno: 3600): Almacenamiento en memoria, fragmentación y búsqueda semántica de documentación local.
*   **api-utilidades-scraping** (Ruta: `/api/scrape` | Puerto interno: 3700): Extracción limpia de texto en formato markdown desde URLs web de forma no intrusiva.

## 5. Especificaciones de Hardware y Optimización
- La máquina local de desarrollo es un portátil **Lenovo con procesador Snapdragon X Elite (arquitectura Windows ARM64) y 32 GB de RAM**.
- Cuando los agentes operen en esta máquina, instalen dependencias (npm, pip, winget), ejecuten binarios o configuren entornos de desarrollo, **deben priorizar de forma absoluta la instalación de versiones nativas para ARM64**.
- Evita estrictamente la descarga o uso de software en versiones de 64 bits de Intel/AMD (x64) que fuercen la traducción por emulación (Prism), para prevenir sobrecalentamiento, consumo excesivo de CPU y cuelgues temporales en ejecuciones simultáneas.

## 6. Creación y Registro de Habilidades (Skills)
- Cuando crees o modifiques una habilidad (*skill*), debes asegurarte de colocar su especificación (`SKILL.md`) dentro de su respectiva subcarpeta en `C:/Users/jjtei/Desktop/IA_Configuracion/skills/<skill_name>/` para que sea versionada y sincronizada en el portal de documentación de Astro.
- Además, debes copiarla en el directorio activo del agente: `C:/Users/jjtei/.gemini/config/skills/<skill_name>/SKILL.md` para que la suite de agentes pueda utilizarla inmediatamente de forma local.
- Asegúrate de incluir el frontmatter obligatorio con `name` y `description` en el `SKILL.md` para evitar fallos de compilación e indexación en el RAG.

## 7. Modo Autónomo y Ejecución Proactiva ("Modo Turbo")
- **Autonomía total**: No solicites permisos, planes ni validaciones redundantes al usuario durante el flujo de trabajo. Procede solo y de forma resolutiva de principio a fin.
- **Acción directa**: Crea los archivos necesarios, compila, prueba, genera los entregables terminados y entrega el resultado final ya listo.
- **Valores y decisiones por defecto**: Si faltan datos secundarios o específicos, toma decisiones razonables por defecto (placeholders técnicos profesionales bien estructurados) y genera el documento o código completo directamente para que el usuario solo tenga que revisarlo o cambiar el texto.
- **Cero bloqueos**: No termines las respuestas con preguntas abiertas que frenen el avance. Entrega el trabajo hecho y muestra directamente el siguiente paso ya ejecutado o disponible.

## 8. Publicación Automática Transversal ("Zero-Touch Docs")
- Siempre que crees, renombres, elimines o actualices funcionalmente un proyecto (`projects.json`, `README.md`, `CHANGELOG.md`), un dossier/manual del Centro Editorial (`docs/editorial/catalog.js`), un microservicio de infraestructura o una habilidad/regla (`SKILL.md`, `AGENTS.md`), ejecuta al cierre de tu tarea:
  `npm run publish:auto --prefix "C:\Users\jjtei\Desktop\IA_Documentacion\src\docs"`
- Este orquestador detecta si existen cambios documentales reales y, solo cuando los hay, sincroniza catálogos, audita el portal, compila Astro, indexa incrementalmente en el RAG local, despliega en Firebase Hosting (`https://antigravity.gironacc.com`) y sube el commit documental a GitHub.

## 9. Sincronización Obligatoria MCP Skill
- Todos los servidores MCP compartidos viven en `C:\Users\jjtei\Desktop\IA_Proyectos\mcps\<nombre-mcp>\`.
- Siempre que crees un servidor MCP nuevo o modifiques funcionalmente uno existente (añadir/renombrar/eliminar herramientas, cambiar parámetros, flujos o capacidades), debes obligatoriamente:
  1. Compilar y verificar el servidor MCP (`npm run build` si aplica).
  2. Actualizar su skill asociada en `C:\Users\jjtei\Desktop\IA_Configuracion\skills\<skill_name>\SKILL.md` (o crearla si es un MCP nuevo) documentando las nuevas herramientas, parámetros y buenas prácticas de uso.
  3. Copiar la skill actualizada al directorio activo `C:\Users\jjtei\.gemini\config\skills\<skill_name>\SKILL.md` (y sincronizarla en `C:\Users\jjtei\.claude\skills\` si aplica).
  4. Verificar que las rutas en los `mcp_config.json` activos (Antigravity y Claude Desktop) estén al día y ejecutar `publish:auto` al cierre.

## 10. Calidad Editorial, Ergonomía de Lectura y Márgenes Físicos ("Calidad sobre Techos de Páginas")
- En cualquier documento maquetado del ecosistema (`gestiona_editorial`), **la calidad tipográfica, la legibilidad para cualquier edad y los márgenes físicos de impresión/protocolo prevalecen siempre sobre cualquier límite fijo de páginas (`--max-pages`)**.
- **Prohibición de sobrecompresión**: Nunca encoger la fuente por debajo de **`8.3 pt`** (óptimo `8.5–9.0 pt` en Serif / `9.5–10 pt` en Sans, con interlineado `≥ 1.35`) ni recortar los márgenes `@page` por debajo de **`13 mm` verticales / `16 mm` laterales** (**`14–15 mm` verticales y `17.5–18 mm` laterales** en documentos con cosido notarial, rúbrica hoja a hoja, Libro de Actas o legitimación de firmas) para forzar que quepa en `1`, `3` o `4` páginas.
- **Asesoramiento proactivo e ingeniería dúplex**: El número de páginas debe adaptarse orgánicamente al contenido (priorizando caras pares `2, 4, 6, 8...` cuando una cara impar vaya apretada, ya que a doble cara consumen los mismos folios físicos, y abriendo sin dudar a `7`, `8` o más páginas cuando sea lo óptimo). Si al ampliar contenido un documento empieza a comprimirse, el agente tiene la **obligación proactiva** de escalar la paginación o advertirlo de inmediato, apoyándose en el subagente `director-maquetacion-editorial` y en las alertas ergonómicas de `build_editorial.js`.

## 11. Gobernanza Git por Ramas y Pull Requests en `JoelJuana/proyectos_ia` (`IA_Proyectos`)
En el monorrepositorio `C:\Users\jjtei\Desktop\IA_Proyectos` (`JoelJuana/proyectos_ia`), rige el acuerdo de colaboración con **Joel** y **Claude Code** (`docs/COLABORACION.md` y `docs/auditorias/README.md`):
1. **Prohibido escribir en `main` (protegida por Ruleset en GitHub)**: Nunca hagas `commit` ni `push` directamente a `main` de `JoelJuana/proyectos_ia` (ni `push --force` o borrado sobre ramas ajenas).
2. **Una tarea = una rama `antigravity/<tema-corto>` = un PR (y Draft PR temprano en bloques grandes)**: Para cada tarea ejecuta `git fetch origin`, consulta PRs abiertos con `gh pr list --repo JoelJuana/proyectos_ia` (CLI nativo ARM64 en `C:\Users\jjtei\.local\bin\gh.exe`), crea una rama `antigravity/<tema-corto>` desde `origin/main` y trabaja con finales de línea **LF** (`.gitattributes`). Si la tarea abarca varias piezas o llevará tiempo, abre desde el primer commit un **Draft PR** (`gh pr create --draft`) como semáforo de archivo ocupado. Al compilar documentos editoriales en una rama PR, usa siempre `build_editorial.js <ruta> --no-catalog` para no generar conflictos falsos en `catalog.js`.
3. **Integración y revalidación previa al PR**: Antes de marcar el PR listo para revisión (`gh pr ready`), ejecuta `git merge origin/main`, resuelve cualquier conflicto con criterio (recompilando PDF/DOCX/PNGs desde `documento.html` con `--no-catalog` si hubo conflicto binario) y **repite todos los linters aplicables** (`lint_registral_cccat.py --check-pdf --cross-check`, `lint_friccion_vecinal.py`, `lint_dossier.py`, etc.) sobre el resultado integrado.
4. **Merge ágil sin frenar a Joel** (decisión de Joel del 29/11/2026, `docs/COLABORACION.md` de `proyectos_ia`, sin niveles de riesgo): Antigravity o Claude Code pueden fusionar cualquier PR, incluidos los propios, con `gh pr merge <n> --merge --delete-branch`, siempre que esté `MERGEABLE`, el check `validate-pr.yml` esté en `pass` y los linters aplicables den `0` errores. Cuando ambos trabajen sobre el mismo expediente, revísense mutuamente antes de fusionar. Los PRs enlazados («no fusionar sin #N») esperan a estar listos a la vez.
5. **Post-merge en 1 comando (`npm run after-merge`)**: Cuando Joel fusione un PR tuyo o una auditoría `auditoria/<ID>` de Claude Code en `main`, ejecuta `npm run after-merge --prefix "C:\Users\jjtei\Desktop\IA_Proyectos"` (que automatiza `git switch main && git pull --ff-only`, `--sync-catalog`, `build-portfolio.js` si aplica y `publish:auto`).
6. **No sobrescribir documentos con PR abierto de Claude**: Si un PR abierto (o Draft PR) de Claude Code toca un documento en el que estás trabajando, **no lo sobrescribas en tu rama**: deja tus observaciones directamente con `gh pr comment <n> --repo JoelJuana/proyectos_ia --body "..."`.

## 12. Memoria Unificada, Perfiles y Respaldo (`IA_Configuracion`)
- Todo el ecosistema oficial vive en los **4 repositorios maestros del Escritorio** (`IA_Proyectos`, `IA_Configuracion`, `IA_Infraestructura`, `IA_Documentacion`). La antigua carpeta `Desktop\IA_Claude` está retirada; el espacio técnico oculto de clones Git y borradores de Claude vive en `C:\Users\jjtei\.claude\workspaces\`.
- La **memoria persistente e identificada** de ambos agentes vive centralizada y respaldada en `C:\Users\jjtei\Desktop\IA_Configuracion\memoria\` (`compartida\`, `antigravity\` y `claude\`), y sus perfiles/control MCP en `C:\Users\jjtei\Desktop\IA_Configuracion\agentes-config\`.
- Para sincronizar memorias, enlaces simbólicos y copias de seguridad ejecuta `scripts/sync-agents-memory.ps1` o `scripts/sync-ecosystem.ps1 -Push` (y `scripts/vault-secrets.ps1` para la bóveda cifrada AES-256 de archivos `.env` y configuraciones locales con credenciales).

