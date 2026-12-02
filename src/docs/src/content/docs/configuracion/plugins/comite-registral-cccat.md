---
title: Plugin "comite-registral-cccat"
description: "Comité de Propiedad Horizontal en Cataluña para Antigravity y Claude Code: 6 agentes expertos (redactor notarial, vecino desconfiado, registrador, fiscalista ATC, abogado-administrador y director de maquetación), motores deterministas en Python, corpus BOE de 409 preceptos con el texto oficial catalán del CCCat, 112 resoluciones y sentencias verificadas, control de reformas normativas y aviso semanal de doctrina nueva. Redacta, audita, cierra Asambleas y prepara la Notaría y el Registro con 0 errores registrales."
---

*   **Ruta en repositorio**: `IA_Configuracion/plugins/comite-registral-cccat/`
*   **Versión**: `v2.8.0`
*   **Estado**: Activo

---

# Comité Registral, Consenso Vecinal, Maquetación Notarial, Fiscal ATC y PH CCCat (`comite-registral-cccat` v2.8.0)

Plugin común de **Antigravity y Claude Code** (**6 agentes expertos**) para redactar, diplomar ante los vecinos, maquetar con ergonomía notarial sin compresión, auditar, celebrar Asambleas y blindar en Notaría y Registro **Estatutos, Reglamentos, Convocatorias, Cartas Explicativas y Dossiers Q&A de Sala, Papeletas nominales, hojas de escrutinio (`.xlsx`, opcionales), Actas bilingües (`ca`/`es`), Certificados, Minutas `.docx`, Modelos 600 ATC, Derramas complejas, Monitorios y Recursos Gubernativos (`DGDyEJ` / `DGSJFP`)** en Cataluña.

## Los 6 Subagentes Especializados del Comité (`agents/`)

1. **`redactor-notarial-cccat`**: Letrado y Oficial Mayor de Notaría en Cataluña (`ca`/`es`). Redacta, armoniza y sincroniza todas las piezas bajo `gestiona_editorial`.
2. **`auditor-consenso-vecinal`**: Estratega de unanimidad y *"Vecino Desconfiado / Abogado del Minoritario"*. Detecta palabras gatillo, asimetrías o sensación de *"traje a medida"* y aplica diplomacia estatutaria (*Escudo económico primero → Facultad simétrica → Límite garantista*) para lograr unanimidad sin perder un ápice de inscribibilidad.
3. **`director-maquetacion-editorial`** *(Nuevo en `v2.4`)*: Guardián transversal de **Calidad Editorial, Ergonomía Senior, Márgenes de Protocolo Notarial/Registral y Eficiencia de Pliego Dúplex A4**. Veta cualquier compresión de fuente (`< 8.3 pt`) o márgenes (`< 13/16 mm` y `< 14.5/18 mm` en Notaría/Libro de Actas) y escala proactivamente el número óptimo de páginas (`2, 4, 6, 7, 8...`) bajo la regla suprema de *«Calidad por encima de techos artificiales»*.
4. **`registrador-calificador`**: Registrador de la Propiedad en Cataluña (*Abogado del Diablo Hipotecario*). Certifica en doble llave que cualquier versión diplomática siga siendo `100 %` inscribible, audita Notas Simples (`art. 20 LH`) y dirige recursos post-calificación (`STC 4/2014`).
5. **`experto-fiscal-atc-catastro`**: Fiscalista inmobiliario y autonómico catalán (**ATC Modelo 600**, Libro VI del Código Tributario de Cataluña `DLeg 1/2024`, `art. 31.2 TRLITPAJD`, IVA obras, `Modelo 184` y Catastro `TRLCI`).
6. **`abogado-administrador-comunidades`**: Letrado procesalista y Administrador de Fincas en Cataluña (monitorios con afección real `4+1` años `art. 553-5.1 CCCat`, impugnaciones `553-31`, pisos turísticos `HUT`, obras/fotovoltaica/VE `553-30.3` y mediación `Ley 15/2009`).

## Arquitectura en Diez Capas Deterministas

1. **Corpus Oficial del BOE (`409` preceptos de `20` normas, con el texto oficial catalán de los `206` preceptos del CCCat) + Catálogo Verificado (`112` resoluciones y sentencias de la Dirección General de Derecho y Entidades Jurídicas, la Dirección General de Seguridad Jurídica y Fe Pública y el TSJC) + `9` Manuales RAG (`00` a `08`) + control de reformas normativas (`control_cambios_normativos.py`)**.
2. **Escáner Psicológico Bilingüe (`ES`/`CA`), Matriz Win-Win y Diff Diplomático (`lint_friccion_vecinal.py`)**:
   - Calcula el **Índice de Riesgo de Alarma Vecinal (`0–100`)** artículo por artículo en castellano y catalán, caza *trajes a medida* nominales, cláusulas punitivas ilegales (*multas, corte de suministros, intereses > 15 %*), muros de letra pequeña (`> 430` palabras), audita la **Matriz Win-Win por Subcomunidad** contra el Censo CSV y genera el reporte **`02b_Comparativa_Antes_Despues_Consenso.md`**.
3. **Linter Jurídico Bilingüe (`ES`/`CA`), Geométrico A4 y Reconciliador Cruzado (`lint_registral_cccat.py` + `audit_expediente_cruzado.py`)**.
4. **Auditor de Tracto Sucesivo desde Notas Simples PDF (`audit_tracto_notas_simples.py`)**.
5. **Motor de Calendario Registral Fecha a Fecha (`calendario_plazos_cccat.py`)**.
6. **Cierre del escrutinio en el acta, el anexo y el certificado (`sync_acta_certificado.py`)**, desde la hoja de cálculo opcional de `export_mesa_asamblea.py` o con selectores de entidades.
7. **Producción Editorial A4 / PDF / `.docx` y Kit de Persuasión en Sala (`generar_documentos_secretaria.py`)**:
   - Subcomandos `papeletas` (3/página A4), `certificado-mora` (1 cara A4), `minuta-docx` (Word nativo) y **`kit-consenso`** (`Carta_Informativa_Vecinos_A4.html` + `Dossier_Objeciones_Sala_QA.md`).
8. **Calculadora de Derramas Complejas sin Descuadre (`reparto_derrama_cccat.py`, `0,00 €` desvío)**.
9. **Motor de Morosidad (`4+1` años) y Simulador Fiscal ATC/AEAT (`liquidar_mora_y_fiscalidad.py`)**.
10. **Defensa Post-Calificación (`defensa_calificacion_negativa.py`) + Orquestador con puntos de control (`comite_registral_core.py`)**.

## Uso en Antigravity y en Claude Code

| | Antigravity | Claude Code |
|---|---|---|
| Agentes | `agents/*.md` tal cual | `control.mjs sync-skills` los copia a `~/.claude/agents` traduciendo herramientas (`read_file` → `Read`, `run_command` → `Bash`…) y rutas (`~/.gemini/config` → `Desktop\IA_Configuracion`) |
| Comité completo | `run_workflow` con `run_comite_registral.py` | `python comite_registral_cli.py --expediente-dir "<carpeta>" --modo <modo>` |
| Agentes expertos | los lanza `agent()` de Antigravity | el comité deja encargos en `comite_registral_outputs/encargos/`; Claude lanza los subagentes (a la vez), guarda sus respuestas y repite el comando |
| Lógica | `comite_registral_core.py` (común) | `comite_registral_core.py` (común) |

Pruebas: `python test_registral_tools.py` (29 pruebas). Las de cierre usan `scripts/datos_prueba/`, anonimizados, para no depender del expediente real.

## Mantener el conocimiento al día

- `python scripts/control_cambios_normativos.py --canal`: avisa si el BOE o el Portal Jurídic de Catalunya han publicado una reforma de alguna norma del corpus y lista las reformas ya publicadas que aún no están en vigor. Su salida se puede enviar tal cual con `npm run canal -- enviar` (repositorio `proyectos_ia`). Con `--doctrina` avisa también de resoluciones nuevas (BOE y DOGC) que aún no están en el catálogo, sin añadirlas.
- **Aviso semanal automático**: la tarea programada de Windows «Comite Registral - control semanal» (`scripts/registrar_tarea_semanal.ps1`) ejecuta cada lunes `aviso_semanal_cccat.py`, que avisa por el canal solo si hay normas reformadas, reformas que entran en vigor en `30` días o doctrina candidata. Es local y no una GitHub Action porque `ia-configuracion` y `proyectos_ia` son privados y el token por defecto de una Action no puede abrir issues en otro repositorio sin añadir un secreto. Al recibir el aviso: regenerar el corpus con `build_corpus_boe.py` en una rama propia y verificar cada resolución candidata (fuente oficial y `lookup_norma.py`) antes de añadirla al catálogo.
- `python scripts/build_doctrina_dgdej.py --textos textos --excluir-catalogo`: prepara un borrador con las resoluciones de la Dirección General sobre propiedad horizontal y derecho de vuelo que aún no están en el catálogo (índice oficial y texto del DOGC). El borrador se revisa y redacta a mano antes de pasar al catálogo.
- `python scripts/build_corpus_boe.py`: regenera el corpus y los manuales `01` a `03` y `08` (siempre en una rama propia).
- La doctrina nueva solo se añade al catálogo tras leer su texto íntegro en la fuente oficial (BOE, DOGC o CENDOJ), con `url` y fecha de verificación.


