---
title: oca-global-identidad
description: "Marca y sistema de diseño OCA Global (v2) para documentos A4, informes, due diligence, presupuestos (pressupost) y presentaciones en castellano o catalán."
---

*   **Ruta de Configuración**: `IA_Configuracion/skills/oca-global-identidad/SKILL.md`

---

# OCA Global · Identidad y Sistema de Diseño (v2)

Usa esta skill para cualquier trabajo con la marca de **OCA Global**: due diligence, notas de reunión, informes técnicos, memorias, propuestas, presupuestos (*pressupost*), presentaciones (*presentació*) o interfaces web.

## 1. Fuente única del sistema de diseño en el monorrepositorio

La fuente oficial compartida entre Antigravity y Claude Code reside en:
`C:\Users\jjtei\Desktop\IA_Proyectos\docs\editorial\OCA Global\_sistema-diseno\`
*(y su preset editorial rápido en `IA_Proyectos\docs\editorial\OCA Global\_identidad\`).*

| Qué necesitas | Archivo a consultar en `_sistema-diseno/` |
|---|---|
| Visión general | `README.md` |
| Colores, tamaños y espaciados | `tokens.json` y `design-system.json` |
| Norma general A4 | `documentos-a4.md` |
| Due diligence preliminar o nota de reunión | `documentos-due-diligence.md` y `plantillas/plantilla_due_diligence.html` |
| Informe técnico, memoria, propuesta o Fase 2 | `documentos-informe-tecnico.md` y `plantillas/plantilla_informe_tecnico.html` |
| Hoja de estilos A4 | `plantillas/style.css` |
| Presentaciones 16:9 | `presentaciones.md` |
| Registro de decisiones de marca | `decisiones.md` |
| Logos y fotografías oficiales | `recursos/logos/` (`oca-logo-transparente.png`) y `recursos/imagenes/` |

*(En sesiones web/Claude con acceso a Artifact externo también existe el espejo https://claude.ai/artifact/Eu8byBZ5wvUMDniN9cxteS).*

## 2. Normas esenciales de marca

- **Colores medidos del logo:** azul corporativo `#0B3356` y rojo `#DE473C` (no usar `#FE473C`). El rojo se usa con moderación y nunca en párrafos.
- **Tipografía:** `Arial Black` (`font-weight: normal`) para títulos y `Arial` para cuerpo y tablas. Prohibido usar `@import` de Google Fonts.
- **Gris de cabecera y pie A4:** `#64748B`. Pie activo en todas las páginas.
- **Formato numérico:** miles con punto (`15.200 €`) y decimales con coma.
- **Cero invención:** no añadir datos, sedes ni cifras corporativas (+90 países, +6.500 profesionales, etc.) sin confirmación expresa.
- **Tono:** sobrio, técnico, en primera persona del plural, sin anglicismos innecesarios ni emojis.
- **Afirmaciones de terceros no verificadas:** recogerlas dentro del bloque `Manifestación de la dirección de [Empresa]`, cerrando con nota explícita de no verificación.
- **Firma por defecto:** Joel Juana Teixidor · Responsable de Innovación · OCA Global.

## 3. Flujo de entrega

Todo documento, presentación o mejora del sistema de diseño de OCA Global se entrega en `docs/editorial/OCA Global/` mediante **rama + Pull Request** en `JoelJuana/proyectos_ia` (usando `build_editorial.js --no-catalog` al compilar dentro de la rama).
