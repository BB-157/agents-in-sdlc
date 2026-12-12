---
title: "Lección 6 - Validar con Playwright MCP"
description: "Configura Playwright MCP y utiliza un servidor de navegador para validar la funcionalidad en páginas reales."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Las pruebas automatizadas resultan más fiables cuando se conectan a herramientas reales. En esta lección añadirás Playwright MCP para que Copilot pueda navegar por la aplicación, inspeccionar el DOM y ejecutar comprobaciones de extremo a extremo.

En esta lección:

- configurarás el servidor MCP de Playwright.
- iniciarás y validarás la aplicación desde Copilot CLI.
- guardarás un conjunto de comprobaciones reproducibles.

## Escenario

La funcionalidad de filtrado ya está implementada. Ahora necesitas comprobarla en un navegador real, no solo mediante pruebas unitarias.

## Configurar Playwright MCP

Sigue la configuración MCP del proyecto y confirma que el servidor aparece como disponible en Copilot CLI.

1. Revisa la configuración MCP del repositorio.
2. Inicia Copilot CLI y comprueba que Playwright MCP está disponible.
3. Pide a Copilot que abra la aplicación y pruebe el filtrado por categoría y editor.

## Validar el comportamiento

Pide a Copilot que:

- inicie la aplicación con el servidor correcto.
- abra el sitio en un navegador.
- pruebe cada filtro y sus combinaciones.
- compruebe el estado sin resultados.
- revise errores de consola y solicitudes fallidas.

Comprueba los cambios con `/diff` antes de aceptarlos.

## Resumen y próximos pasos

Has conectado Playwright MCP y utilizado un navegador real para validar la interfaz. A continuación, crearás un agente de QA.

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
