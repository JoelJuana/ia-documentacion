---
title: Introducción a las Habilidades (Skills)
description: Guía de introducción técnica al catálogo de habilidades (skills) de la suite de agentes del monorepositorio.
template: doc
sidebar:
  order: 1
---

Las **Skills** (habilidades) son extensiones de automatización personalizadas que se configuran y mantienen de forma centralizada en el repositorio [`IA_Configuracion`](/configuracion/introduccion/) (`IA_Configuracion/skills/`) con sincronización bidireccional hacia `~/.gemini/config/skills/`.

Al compilar o ejecutar la publicación automática (`npm run publish:auto`), estas habilidades se propagan y documentan de inmediato en todo el ecosistema.

---

## Catálogo de Habilidades Activas (18)

Selecciona una de las habilidades en la barra lateral o a través de las siguientes tarjetas para consultar su propósito y manual de instrucciones detallado:

<div class="dashboard-grid">
  <a href="/agente/skills/auditoria/" class="dashboard-card">
    <h3>auditoria</h3>
    <p>Protocolo de auditoría cruzada y mejora continua mediante ramas y Pull Requests sobre los repositorios oficiales (IA_Proyectos, IA_Configuracion e IA_Infraestructura).</p>
  </a>
  <a href="/agente/skills/crea_proyecto/" class="dashboard-card">
    <h3>crea_proyecto</h3>
    <p>Lanza la interfaz web de Project Creator para crear un nuevo proyecto. Úsalo cuando el usuario diga "crea proyecto", "crear proyecto", "nuevo proyecto", "quiero crear un proyecto" o expresiones similares.</p>
  </a>
  <a href="/agente/skills/formato-joel/" class="dashboard-card">
    <h3>formato-joel</h3>
    <p>Formato personal de Joel Juana Teixidor (estilo institucional de CP Mercat Devesa) para actas, escritos y documentos propios fuera de OCA y Nascor.</p>
  </a>
  <a href="/agente/skills/formato-nascor/" class="dashboard-card">
    <h3>formato-nascor</h3>
    <p>Formato de marca Nascor (identidad provisional v0.1) para documentos, informes y presentaciones de Nascor.</p>
  </a>
  <a href="/agente/skills/gestiona_business_plan/" class="dashboard-card">
    <h3>gestiona_business_plan</h3>
    <p>Estándar técnico, guía y plantilla base para simuladores financieros y Business Plans interactivos con fiscalidad AEAT avanzada y sincronización remota en la nube.</p>
  </a>
  <a href="/agente/skills/gestiona_conocimiento/" class="dashboard-card">
    <h3>gestiona_conocimiento</h3>
    <p>Indexa documentación multimodo (.md, .html, .json) y consulta las 4 colecciones aisladas de la base de conocimiento local (RAG v1.5 con puente bilingüe ES/CA, sinónimos financieros, ventana de contexto contiguo e indexación por lotes) a través de /api/rag del Gateway.</p>
  </a>
  <a href="/agente/skills/gestiona_diseno/" class="dashboard-card">
    <h3>gestiona_diseno</h3>
    <p>Recupera recursos de diseño (paletas de colores, combinaciones tipográficas Google Fonts y plantillas HTML/CSS de mockups) para interfaces de usuario premium. Úsalo cuando crees o mejores aplicaciones web para dotarlas de una estética visual profesional a través de la ruta /api/design del Gateway.</p>
  </a>
  <a href="/agente/skills/gestiona_documentacion/" class="dashboard-card">
    <h3>gestiona_documentacion</h3>
    <p>Redacta, estructura, maqueta y valida documentación técnica y de procedimientos en portales Astro Starlight del monorepositorio bajo el estándar Diátaxis y el estándar corporativo sin emojis.</p>
  </a>
  <a href="/agente/skills/gestiona_dominios/" class="dashboard-card">
    <h3>gestiona_dominios</h3>
    <p>Inicia el servidor de Gestión Dominios y automatiza la validación de dominios y creación de subdominios CNAME. Úsalo cuando el usuario pida comprobar la disponibilidad de un dominio, crear registros DNS CNAME, levantar el agente de Gestión Dominios o frases similares.</p>
  </a>
  <a href="/agente/skills/gestiona_editorial/" class="dashboard-card">
    <h3>gestiona_editorial</h3>
    <p>Maquetacion profesional de documentos en formato editorial con calidad de imprenta y exportacion instantanea a PDF vectorial (A4) y Word (.docx). Soporta 4 presets corporativos y tecnicos (oca_global, actas_comunidad, dossier_financiero, seat_124_taller) con control granular de saltos de pagina y tipografia avanzada.</p>
  </a>
  <a href="/agente/skills/gestiona_fierbase/" class="dashboard-card">
    <h3>gestiona_fierbase</h3>
    <p>Inicializa proyectos de Firebase y gestiona sus servicios (Firestore, Auth, Hosting) de forma centralizada utilizando la API REST local del microservicio infra-firebase. Úsalo cuando el usuario solicite base de datos Firestore, autenticación o despliegues de Firebase, asegurando que todas las peticiones pasen por el Gateway de infraestructura.</p>
  </a>
  <a href="/agente/skills/gestiona_fusion360/" class="dashboard-card">
    <h3>gestiona_fusion360</h3>
    <p>Diseña, parametriza, inspecciona visualmente y exporta piezas CAD 3D (STEP, STL, 3MF, F3D, DXF) en Autodesk Fusion mediante el servidor MCP local fusion360-mcp-lab.</p>
  </a>
  <a href="/agente/skills/gestiona_github/" class="dashboard-card">
    <h3>gestiona_github</h3>
    <p>Sin descripción detallada.</p>
  </a>
  <a href="/agente/skills/gestiona_infraestructura/" class="dashboard-card">
    <h3>gestiona_infraestructura</h3>
    <p>Arranca, detiene y verifica el estado de todos los microservicios de infraestructura local (Gateway, GitHub, Firebase, Project Creator, Domain Manager, Design Assets, RAG, Scraping). Úsalo cuando el usuario diga "arranca infra", "activa infraestructura", "levanta los servicios", "para infra", "detén servicios", "estado de infra", "health check" o expresiones similares.</p>
  </a>
  <a href="/agente/skills/gestiona_scraping/" class="dashboard-card">
    <h3>gestiona_scraping</h3>
    <p>Extrae texto limpio y estructurado en formato Markdown de cualquier página web pública para análisis, documentación o alimentación de RAG. Úsalo cuando necesites consultar una URL, leer un artículo o descargar información técnica web a través del endpoint /api/scrape del Gateway.</p>
  </a>
  <a href="/agente/skills/gestiona_workspace/" class="dashboard-card">
    <h3>gestiona_workspace</h3>
    <p>Habilidad para interactuar con los servicios de Google Workspace (Drive, Sheets, Calendar y Apps Script) mediante el servidor MCP local para gestionar y automatizar tareas de oficina.</p>
  </a>
  <a href="/agente/skills/oca-global-identidad/" class="dashboard-card">
    <h3>oca-global-identidad</h3>
    <p>Marca y sistema de diseño OCA Global (v2) para documentos A4, informes, due diligence, presupuestos (pressupost) y presentaciones en castellano o catalán.</p>
  </a>
  <a href="/agente/skills/selector-formato/" class="dashboard-card">
    <h3>selector-formato</h3>
    <p>Decide el formato de identidad visual (OCA Global, Nascor, Joel o libre) antes de crear o maquetar cualquier documento, presentación, informe o diseño.</p>
  </a>
</div>
