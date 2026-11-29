---
title: auditoria
description: "Protocolo de auditoría cruzada y mejora continua mediante ramas y Pull Requests sobre los repositorios oficiales (IA_Proyectos, IA_Configuracion e IA_Infraestructura)."
---

*   **Ruta de Configuración**: `IA_Configuracion/skills/auditoria/SKILL.md`

---

# Auditoría y Mejora Continua por Pull Request (Antigravity Claude Code)

Protocolo compartido cuando Joel solicita **«audita»**, **«haz una auditoría»** o **«revisa y mejora»** un documento, código, skill o servicio cualquiera del ecosistema.

## 1. Principio de Simetría (4 Pilares Oficiales)

Toda auditoría o mejora descubierta —sea en un documento de `IA_Proyectos`, en un linter/skill de `IA_Configuracion` o en un servicio de `IA_Infraestructura`— **se entrega directamente como una rama + Pull Request en su repositorio oficial de GitHub**, para que ambos agentes compartan una única fuente de verdad:

| Ámbito auditado / mejorado | Repositorio GitHub | Clon de Claude Code | Copia de Antigravity |
|---|---|---|---|
| Proyectos, dossieres, estatutos, presentaciones | `JoelJuana/proyectos_ia` | `~/.claude/workspaces/_repos/proyectos_ia` | `Desktop\IA_Proyectos` |
| Skills, reglas, identidades, comités y linters | `JoelJuana/ia-configuracion` | `~/.claude/workspaces/_repos/ia-configuracion` | `Desktop\IA_Configuracion` |
| Microservicios locales y Gateway/RAG | `JoelJuana/ia-infraestructura` | `~/.claude/workspaces/_repos/ia-infraestructura` | `Desktop\IA_Infraestructura` |

*(Los borradores temporales de análisis previos al PR pueden apoyarse en `~/.claude/workspaces/_borradores/`, pero el entregable oficial viaja siempre al repositorio correspondiente).*

## 2. Flujo de Auditoría Documental en `proyectos_ia`

1. **Sincronizar y revisar PRs activos:** `git fetch origin` y `gh pr list --repo JoelJuana/proyectos_ia`. Si la auditoría abarca múltiples piezas (p. ej. un expediente completo de Junta/Asamblea), abre un **Draft PR** temprano (`gh pr create --draft`) como semáforo de documentos en curso.
2. **Rama:** `auditoria/<ID>` (p. ej. `auditoria/AUD-AAAA-MM-DD_<codigo>`) creada desde `origin/main` (o desde el commit auditado).
3. **Verificación determinista sin citas de memoria:**
   - Propiedad Horizontal Cataluña: `cccat_lookup_norma`, `lint_registral_cccat.py --check-pdf --cross-check` y `lint_friccion_vecinal.py` (`0` bloqueantes y `0/100` riesgo vecinal).
   - Dossier Bancario: `modelo_verdad.json`, `lookup_fiscal_boe.py` y `lint_dossier.py`.
4. **Compilación limpia sin ensuciar el catálogo global:**
   ```bash
   node "C:/Users/jjtei/.gemini/config/skills/gestiona_editorial/scripts/build_editorial.js" <ruta/documento.html> --no-catalog
   ```
   *(Actualiza PDF, DOCX, `preview/*.png` y `editorial.meta.json` dentro del propio clon sin tocar `docs/editorial/catalog.js` ni escribir fuera del clon).*
5. **Expediente trazable en el PR:** junto con el documento corregido en su ruta real, añade `docs/auditorias/<ID>/` con `INFORME.md` (hallazgos `H01…` y dependencias `D01…`), `CAMBIOS.md` (`C01…`), `MANIFIESTO.json` y `evidencias/` (salidas reales de linters y diff de palabras).
6. **Integrar `origin/main` y validar antes de promover:** `git merge origin/main`, resolver conflictos (si choca un PDF/DOCX binario, resolver `documento.html` y recompilar con `--no-catalog`), ejecutar `npm run validate:pr` y subir con `git push -u origin <rama>`.
7. **Aprobación y Merge:** según el nivel de riesgo (`docs/COLABORACION.md`), revisa y fusiona el otro agente o Joel, seguido de `npm run after-merge --prefix "C:\Users\jjtei\Desktop\IA_Proyectos"`.
