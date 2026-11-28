---
title: Plugin "comite-registral-cccat"
description: "Suite integral v2.3.1 (5 agentes expertos + 15 motores deterministas bilingües ES/CA) para Propiedad Horizontal en Cataluña: Sándwich de Doble Llave con 'Vecino Desconfiado' (auditor-consenso-vecinal + lint_friccion_vecinal.py con Matriz Win-Win, detector punitivo y Diff Diplomático + kit-consenso dinámico), 376 preceptos BOE + 17 resoluciones, cierre 1-clic desde Excel (--from-excel), Notas Simples vs Censo (art. 20 LH), derramas 0,00 € desvío, Modelo 600 ATC / monitorios 4+1 años y defensa STC 4/2014."
---

*   **Ruta en repositorio**: `IA_Configuracion/plugins/comite-registral-cccat/`
*   **Versión**: `v2.3.1`
*   **Estado**: Activo

---

# Comité Registral, Consenso Vecinal, Fiscal ATC y Propiedad Horizontal CCCat (`comite-registral-cccat` v2.3.1)

Plugin especializado de Antigravity (**Unanimity & Industrial End-to-End Edition · 5 Agentes Expertos**) para redactar, diplomar ante los vecinos, auditar, celebrar Asambleas y blindar en Notaría y Registro **Estatutos, Reglamentos, Convocatorias, Cartas Explicativas y Dossiers Q&A de Sala, Papeletas nominales, Mesas en Excel vivo (`.xlsx`), Actas bilingües (`ca`/`es`), Certificados, Minutas `.docx`, Modelos 600 ATC, Derramas complejas, Monitorios y Recursos Gubernativos (`DGDyEJ` / `DGSJFP`)** en Cataluña.

## Los 5 Subagentes Especializados del Comité (`agents/`)

1. **`redactor-notarial-cccat`**: Letrado y Oficial Mayor de Notaría en Cataluña (`ca`/`es`). Redacta, armoniza y sincroniza todas las piezas bajo `gestiona_editorial`.
2. **`auditor-consenso-vecinal`** *(Nuevo en `v2.3`)*: Estratega de unanimidad y *"Vecino Desconfiado / Abogado del Minoritario"*. Detecta palabras gatillo, asimetrías o sensación de *"traje a medida"* y aplica diplomacia estatutaria (*Escudo económico primero → Facultad simétrica → Límite garantista*) para lograr unanimidad sin perder un ápice de inscribibilidad.
3. **`registrador-calificador`**: Registrador de la Propiedad en Cataluña (*Abogado del Diablo Hipotecario*). Certifica en doble llave que cualquier versión diplomática siga siendo `100 %` inscribible, audita Notas Simples (`art. 20 LH`) y dirige recursos post-calificación (`STC 4/2014`).
4. **`experto-fiscal-atc-catastro`**: Fiscalista inmobiliario y autonómico catalán (**ATC Modelo 600**, Libro VI del Código Tributario de Cataluña `DLeg 1/2024`, `art. 31.2 TRLITPAJD`, IVA obras, `Modelo 184` y Catastro `TRLCI`).
5. **`abogado-administrador-comunidades`**: Letrado procesalista y Administrador de Fincas en Cataluña (monitorios con afección real `4+1` años `art. 553-5.1 CCCat`, impugnaciones `553-31`, pisos turísticos `HUT`, obras/fotovoltaica/VE `553-30.3` y mediación `Ley 15/2009`).

## Arquitectura en Diez Capas Deterministas (`v2.3.0`)

1. **Corpus Oficial del BOE (`376` preceptos de `20` normas) + Catálogo Verificado (`17` resoluciones) + `8` Manuales RAG (`00` a `07`)**.
2. **Escáner Psicológico Bilingüe (`ES`/`CA`), Matriz Win-Win y Diff Diplomático (`lint_friccion_vecinal.py` v2.3.1)**:
   - Calcula el **Índice de Riesgo de Alarma Vecinal (`0–100`)** artículo por artículo en castellano y catalán, caza *trajes a medida* nominales, cláusulas punitivas ilegales (*multas, corte de suministros, intereses > 15 %*), muros de letra pequeña (`> 430` palabras), audita la **Matriz Win-Win por Subcomunidad** contra el Censo CSV y genera el reporte **`02b_Comparativa_Antes_Despues_Consenso.md`**.
3. **Linter Jurídico Bilingüe (`ES`/`CA`), Geométrico A4 y Reconciliador Cruzado (`lint_registral_cccat.py` + `audit_expediente_cruzado.py`)**.
4. **Auditor de Tracto Sucesivo desde Notas Simples PDF (`audit_tracto_notas_simples.py`)**.
5. **Motor de Calendario Registral Fecha a Fecha (`calendario_plazos_cccat.py`)**.
6. **Cierre 1-Clic desde Excel Vivo "Día D" (`export_mesa_asamblea.py` -> `--from-excel` en `sync_acta_certificado.py`)**.
7. **Producción Editorial A4 / PDF / `.docx` y Kit de Persuasión en Sala (`generar_documentos_secretaria.py`)**:
   - Subcomandos `papeletas` (3/página A4), `certificado-mora` (1 cara A4), `minuta-docx` (Word nativo) y **`kit-consenso`** (`Carta_Informativa_Vecinos_A4.html` + `Dossier_Objeciones_Sala_QA.md`).
8. **Calculadora de Derramas Complejas sin Descuadre (`reparto_derrama_cccat.py`, `0,00 €` desvío)**.
9. **Motor de Morosidad (`4+1` años) y Simulador Fiscal ATC/AEAT (`liquidar_mora_y_fiscalidad.py`)**.
10. **Defensa Post-Calificación (`defensa_calificacion_negativa.py`) + Orquestador con Checkpoints (`run_comite_registral.py`)**.

