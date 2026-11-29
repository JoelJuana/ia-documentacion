---
title: Introducción a la Configuración
description: Guía de introducción técnica al repositorio de configuración del agente de IA.
---

*   **Ruta en repositorio**: `IA_Configuracion/`

---

# IA_Configuracion — Cerebro Único, Skills y Backup de Agentes (`Antigravity` + `Claude`)

Repositorio privado (`JoelJuana/ia-configuracion`) que centraliza, identifica y respalda en GitHub las **skills**, **plugins / comités de agentes expertos**, **reglas globales**, **perímetro MCP** y la **memoria aprendida** tanto de **Antigravity** (`~/.gemini`) como de **Claude** (`~/.claude` y `%APPDATA%\Claude`).

## Estructura

```text
├── AGENTS.md                 → Reglas globales transversales del ecosistema
├── memoria/                  → Memoria unificada, identificada y respaldada en GitHub
│   ├── compartida/           → Preferencias de Joel y contexto común para AMBOS agentes
│   ├── antigravity/          → Espejo sincronizado con ~/.gemini/antigravity/knowledge
│   └── claude/               → Destino enlazado (Junction) desde ~/.claude/projects/*/memory
├── agentes-config/           → Configuración específica y motor de control por agente
│   ├── antigravity/          → GEMINI.md + plantilla MCP limpia
│   └── claude/               → CLAUDE.md + REGLAS_CLAUDE.md + control/ (MCPs filesystem y ecosistema)
├── skills/                   → Habilidades compartidas por Antigravity y Claude
├── plugins/                  → Comités de agentes expertos (Registral CCCat y Dossier Bancario)
├── proyectos-reglas/         → Reglas específicas por proyecto
├── scripts/                  → Sincronización de memoria, continuidad de negocio y bóveda AES-256
│   ├── sync-agents-memory.ps1 → Enlaza memorias, reglas, skills y MCPs en ~/.gemini y ~/.claude
│   ├── sync-ecosystem.ps1     → Sincroniza memorias + escáner anti-fugas + respaldo en GitHub
│   ├── vault-secrets.ps1      → Bóveda cifrada AES-256 + HMAC para .env y credenciales locales
│   └── restore-ecosystem.ps1  → Reconstrucción integral en portátil nuevo (Windows ARM64)
└── install.ps1               → Instalador automático de ~/.gemini/config
```

## Comandos Clave de Memoria y Copia de Seguridad

### 1. Sincronizar memorias y enlaces locales (`Antigravity` `IA_Configuracion` `Claude`)
```powershell
powershell -ExecutionPolicy Bypass -File "$env:USERPROFILE\Desktop\IA_Configuracion\scripts\sync-agents-memory.ps1"
```

### 2. Auditar estado y subir copia de seguridad completa a GitHub (4 Pilares + Memorias)
```powershell
# Solo auditar estado y seguridad de remotos
powershell -ExecutionPolicy Bypass -File "$env:USERPROFILE\Desktop\IA_Configuracion\scripts\sync-ecosystem.ps1"

# Respaldar todo hacia GitHub (bloquea automáticamente si detecta tokens expuestos)
powershell -ExecutionPolicy Bypass -File "$env:USERPROFILE\Desktop\IA_Configuracion\scripts\sync-ecosystem.ps1" -Push
```

### 3. Bóveda Cifrada AES-256 para `.env` y credenciales locales (`mcp_config.json`, `.credentials.json`)
```powershell
# Ver inventario de archivos sensibles locales (no subidos nunca en texto plano a GitHub)
powershell -ExecutionPolicy Bypass -File "$env:USERPROFILE\Desktop\IA_Configuracion\scripts\vault-secrets.ps1" -Action Inventory

# Exportar bóveda cifrada .vault.enc segura para guardar en Google Drive o USB
powershell -ExecutionPolicy Bypass -File "$env:USERPROFILE\Desktop\IA_Configuracion\scripts\vault-secrets.ps1" -Action Export
```

### 4. Verificar perímetro MCP y motores de Claude Desktop
```powershell
node "$env:USERPROFILE\Desktop\IA_Configuracion\agentes-config\claude\control\control.mjs" status
node "$env:USERPROFILE\Desktop\IA_Configuracion\agentes-config\claude\control\control.mjs" test
```

### 5. Reconstruir todo el ecosistema desde cero en un portátil nuevo
```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/JoelJuana/ia-configuracion/main/scripts/restore-ecosystem.ps1" -OutFile "$env:TEMP\restore-ecosystem.ps1"
powershell -ExecutionPolicy Bypass -File "$env:TEMP\restore-ecosystem.ps1" -VaultPath "C:\Ruta\ecosystem-secrets.vault.enc"
```

## Seguridad (Política de Lista Blanca en `.gitignore`)

Solo se versionan archivos explícitamente permitidos (`skills/`, `plugins/`, `memoria/`, `agentes-config/`, `proyectos-reglas/`, `scripts/`, `AGENTS.md`, `README.md`, `install.ps1`).  
**Nunca se suben en texto plano:** `config.json`, `mcp_config.json`, `claude_desktop_config.json`, `.credentials.json`, archivos `.env`, bases SQLite ni logs locales.

