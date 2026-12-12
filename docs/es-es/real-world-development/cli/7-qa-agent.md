---
title: "Lección 7 - Crear un agente de QA"
description: "Crea un agente especializado que revise las comprobaciones de calidad y los resultados del navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

En esta lección crearás un agente de QA reutilizable para que revise la funcionalidad antes de que se incorpore.

En esta lección:

- definirás el alcance y las herramientas del agente.
- solicitarás una revisión independiente de pruebas y navegador.
- integrarás sus resultados en el flujo de trabajo.

## Crear el agente

Usa los agentes personalizados de Copilot CLI para definir el agente de QA dentro del repositorio. Indica claramente qué debe revisar: lint, pruebas, errores de consola, accesibilidad y coincidencia con la incidencia.

## Ejecutar la revisión

Pide al agente que revise la funcionalidad actual y que informe los resultados por categoría. Los resultados deben distinguir entre fallos confirmados, riesgos y elementos que no pudo comprobar.

## Resumen y próximos pasos

El agente de QA proporciona una revisión especializada y repetible. A continuación, crearás la solicitud de incorporación de cambios.

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
