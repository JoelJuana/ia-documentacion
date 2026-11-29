---
title: Instalación y Setup
description: Script de instalación y setup del entorno de los agentes.
---

El script `install.ps1` permite realizar la instalación y despliegue del repositorio de configuración de agentes de forma local en la máquina de desarrollo.

```powershell
<#
.SYNOPSIS
    Instala o vincula la configuracion del agente Antigravity/Gemini (modelo de copia unica).
.DESCRIPTION
    1. Si existe Desktop\IA_Configuracion (repositorio oficial del ecosistema), vincula
       ~/.gemini/config como enlace directo (NTFS Junction) hacia Desktop\IA_Configuracion,
       preservando intactos los archivos locales ignorados por Git (config.json, mcp_config.json,
       .migrated, .env y projects/*). Asi existe una sola copia fisica y nunca se desfasa.
    2. Si no existe Desktop\IA_Configuracion (instalacion independiente), clona el repositorio
       en ~/.gemini/config con core.autocrlf=input para respetar .gitattributes (LF).
.NOTES
    Repositorio: https://github.com/JoelJuana/ia-configuracion
    Autor: Joel Juana
#>

param(
    [switch]$Force,
    [string]$DesktopConfigDir = (Join-Path $env:USERPROFILE "Desktop\IA_Configuracion"),
    [string]$TargetDir = (Join-Path $env:USERPROFILE ".gemini\config")
)

Set-StrictMode -Version Latest
$ErrorActionPreference = "Stop"

$RepoUrl = "https://github.com/JoelJuana/ia-configuracion.git"
$GeminiRoot = Split-Path -Parent $TargetDir
New-Item -ItemType Directory -Path $GeminiRoot -Force | Out-Null

Write-Host ""
Write-Host "================================================" -ForegroundColor Cyan
Write-Host "  Gemini Agent Config -- Instalador Automatico  " -ForegroundColor Cyan
Write-Host "================================================" -ForegroundColor Cyan
Write-Host ""

if (-not (Get-Command git -ErrorAction SilentlyContinue)) {
    Write-Host "[ERROR] Git no esta instalado. Instala Git primero: https://git-scm.com/downloads" -ForegroundColor Red
    exit 1
}

# Modo 1 (Preferido): Copia unica mediante NTFS Junction hacia Desktop\IA_Configuracion
if (Test-Path (Join-Path $DesktopConfigDir ".git")) {
    git -C $DesktopConfigDir config core.autocrlf input

    if (Test-Path $TargetDir) {
        $item = Get-Item -LiteralPath $TargetDir -Force
        if ($item.LinkType) {
            $resolvedTarget = (Get-Item -Path $TargetDir -Force).FullName.TrimEnd('\')
            $expectedTarget = (Get-Item -LiteralPath $DesktopConfigDir -Force).FullName.TrimEnd('\')
            if ($resolvedTarget -ieq $expectedTarget) {
                Write-Host "[OK] ~/.gemini/config ya es un enlace (Junction) activo hacia $DesktopConfigDir." -ForegroundColor Green
                exit 0
            }
            cmd /c rmdir "$TargetDir" | Out-Null
        } else {
            if (-not $Force) {
                $confirm = Read-Host "Convertir $TargetDir en enlace (Junction) unico hacia $DesktopConfigDir? (S/N)"
                if ($confirm -ne "S" -and $confirm -ne "s") {
                    Write-Host "[INFO] Operacion cancelada por el usuario." -ForegroundColor Yellow
                    exit 0
                }
            }

            # Preservar intactos archivos locales de sesion ignorados por Git (mas recientes)
            foreach ($localFile in @("config.json", "mcp_config.json", ".migrated", ".env")) {
                $srcF = Join-Path $TargetDir $localFile
                $dstF = Join-Path $DesktopConfigDir $localFile
                if (Test-Path $srcF) {
                    if (-not (Test-Path $dstF) -or (Get-Item -Force $srcF).LastWriteTimeUtc -gt (Get-Item -Force $dstF).LastWriteTimeUtc) {
                        Copy-Item -LiteralPath $srcF -Destination $dstF -Force
                    }
                }
            }
            $srcProjects = Join-Path $TargetDir "projects"
            $dstProjects = Join-Path $DesktopConfigDir "projects"
            if (Test-Path $srcProjects) {
                New-Item -ItemType Directory -Path $dstProjects -Force | Out-Null
                Get-ChildItem -LiteralPath $srcProjects -File -Force | ForEach-Object {
                    $dstP = Join-Path $dstProjects $_.Name
                    if (-not (Test-Path $dstP) -or $_.LastWriteTimeUtc -gt (Get-Item -Force $dstP).LastWriteTimeUtc) {
                        Copy-Item -LiteralPath $_.FullName -Destination $dstP -Force
                    }
                }
            }

            Remove-Item -LiteralPath $TargetDir -Recurse -Force
        }
    }

    New-Item -ItemType Junction -Path $TargetDir -Target $DesktopConfigDir | Out-Null
    Write-Host "[OK] Copia unica configurada: $TargetDir -> $DesktopConfigDir (Junction)" -ForegroundColor Green
    exit 0
}

# Modo 2 (Equipo sin Desktop\IA_Configuracion): Clon Git directo con finales de linea LF
if (-not (Test-Path $TargetDir)) {
    Write-Host "[INFO] Clonando repositorio en: $TargetDir" -ForegroundColor Green
    git clone -c core.autocrlf=input $RepoUrl $TargetDir
    if ($LASTEXITCODE -ne 0) {
        Write-Host "[ERROR] Fallo al clonar el repositorio." -ForegroundColor Red
        exit 1
    }
    Write-Host "[OK] Configuracion instalada correctamente en: $TargetDir" -ForegroundColor Green
    exit 0
}

if (Test-Path (Join-Path $TargetDir ".git")) {
    git -C $TargetDir config core.autocrlf input
    git -C $TargetDir pull --ff-only origin main
    exit $LASTEXITCODE
}

Write-Host "[WARN] $TargetDir existe sin Git y no se encontro $DesktopConfigDir. Ejecuta restore-ecosystem.ps1." -ForegroundColor Yellow

```
