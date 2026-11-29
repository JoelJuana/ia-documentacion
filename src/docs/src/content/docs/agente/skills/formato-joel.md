---
title: formato-joel
description: "Formato personal de Joel Juana Teixidor (estilo institucional de CP Mercat Devesa) para actas, escritos y documentos propios fuera de OCA y Nascor."
---

*   **Ruta de Configuración**: `IA_Configuracion/skills/formato-joel/SKILL.md`

---

# Formato Joel

Formato de los documentos propios de Joel Juana Teixidor fuera de OCA Global y Nascor. Se basa en el estilo de la **CP Mercat Devesa**: sobrio, jurídico e institucional.

## Fuente en el monorrepositorio

La fuente completa reside en `C:\Users\jjtei\Desktop\IA_Proyectos\docs\editorial\CP Mercat Devesa\_identidad\`:

- `style.css`: medidas y estilos base.
- `IDENTIDAD_CORPORATIVA.md`: criterios visuales y registrales.
- `plantilla_*.html` y `reglas_*.md`: plantillas y reglas por tipo de documento.

Para documentos de comunidad de propietarios en Cataluña (convocatoria, acta, certificado, estatutos), aplica obligatoriamente las reglas de `verifica_registral_cccat` (Libro Quinto del CCCat, `lint_registral_cccat.py` y `lint_friccion_vecinal.py`).

## Estilo visual

- **Documentos oficiales para Notaría / Registro / Libro de Actas (`actas_comunidad`):** estándar **monocromo notarial** (`#111827` títulos y filetes, `#1F2937` cuerpo, `#4B5563` subtítulos, fondo blanco sin cajas azules), márgenes generosos (`14–15 mm` verticales y `17.5–18 mm` laterales) y cuerpo `Merriweather` `≥ 8.5 pt` (`line-height ≥ 1.36`).
- **Documentos internos de trabajo o escritos propios de Joel:** puede usarse el acento azul institucional (`#1B3A5C` principal, `#2B6CB0` secundario, cajas suaves `#F8FAFC`).
- **Tipografía:** `Inter` para cabeceras, títulos, metadatos, tablas y firmas; `Merriweather` para cuerpo expositivo.

## Redacción

- Cero invención: si falta un dato, pregunta o deja marcador explícito `[entre corchetes]`.
- Las actas del Libro de Actas de la Comunidad en Cataluña se redactan en catalán; el resto según solicite el usuario.
- Firma personal por defecto: **Joel Juana Teixidor**, sin cargo de OCA Global ni de Nascor.
- Prohibido mezclar logos, colores o referencias de OCA Global o Nascor.
