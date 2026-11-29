---
title: selector-formato
description: "Decide el formato de identidad visual (OCA Global, Nascor, Joel o libre) antes de crear o maquetar cualquier documento, presentación, informe o diseño."
---

*   **Ruta de Configuración**: `IA_Configuracion/skills/selector-formato/SKILL.md`

---

# Selector de formato

Antes de crear o maquetar cualquier documento, presentación, informe, plantilla o diseño, decide **un solo formato** con estas reglas y en este orden. La primera que se cumpla manda.

## Los cuatro formatos

| Formato | Cuándo | Skill que se carga |
|---|---|---|
| **OCA Global** | Trabajo para OCA Global o sus proyectos (Innovación, IA, due diligence de proveedores como Àlabe, pressupost OCA…) | `oca-global-identidad` |
| **Nascor** | Trabajo para Nascor | `formato-nascor` |
| **Joel** | Documentos propios de Joel Juana Teixidor fuera de OCA y Nascor: comunidad de propietarios (CP Mercat Devesa), actas, escritos y documentos personales | `formato-joel` |
| **Libre** | Pruebas, borradores, experimentos o cualquier cosa que no deba llevar marca | Ninguna |

## Cómo decidir

1. **Lo dice el usuario.** "Formato OCA", "formato Nascor", "formato Joel", "formato libre", "sin formato" o "es una prueba". Esto gana siempre, aunque el tema apunte a otro.
2. **Lo dice la carpeta o el archivo de origen:**
   - `editorial.meta.json` con `"preset": "oca_global"`, o una carpeta `OCA Global` → OCA Global.
   - `"preset": "actas_comunidad"`, o una carpeta `CP Mercat Devesa` → Joel.
   - Una carpeta o archivo con "Nascor" en el nombre → Nascor.
3. **Lo dice el contenido:** si menciona a OCA Global, Nascor o Devesa como destinatario o autor del documento.
4. **Si no está claro, pregunta una sola vez** con cuatro opciones: OCA Global, Nascor, Joel, Libre.

## Nunca

- Mezclar formatos en un mismo documento: ni logo, colores o tipografía de uno en otro.
- Poner el logo, el nombre o la firma corporativa de OCA o de Nascor en un documento Joel o Libre.
- Cambiar de formato a mitad de trabajo sin indicarlo al usuario.

## Formato Libre

- Diseño neutro y sobrio, sin logos ni nombres de empresa.
- Fuente de sistema (`system-ui` o `Arial`), texto gris oscuro `#1F2937` sobre blanco y un solo acento gris azulado `#475569`.
- Marca `PRUEBA` o `BORRADOR` en la cabecera si es un documento.

## Ubicación oficial de entregables (4 Pilares)

- Todos los entregables definitivos de clientes o proyectos viven en **`IA_Proyectos`** (`docs/editorial/<Ámbito>/` o `apps/`), subidos siempre mediante **rama + Pull Request** a `JoelJuana/proyectos_ia`.
- Antigravity trabaja en `C:\Users\jjtei\Desktop\IA_Proyectos`; Claude Code trabaja en su clon `C:\Users\jjtei\.claude\workspaces\_repos\proyectos_ia` (usando `C:\Users\jjtei\.claude\workspaces\_borradores\` solo para pruebas efímeras no definitivas).
