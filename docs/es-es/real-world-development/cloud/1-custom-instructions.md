---
title: "Lección 1 - Instrucciones personalizadas"
description: "Añade directrices del repositorio que el agente de la nube pueda seguir."
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

Las instrucciones personalizadas permiten proporcionar al agente contexto sobre el proyecto, los estándares de código y las comprobaciones obligatorias.

En esta lección:

- crearás instrucciones del repositorio.
- incluirás directrices limitadas por ruta.
- asignarás una incidencia para comprobar su efecto.

## Crear las instrucciones

Edita `.github/copilot-instructions.md` y conserva el resumen del proyecto, las reglas de formato y los comandos de comprobación relevantes. Añade instrucciones específicas en `.github/instructions/*.instructions.md` solo cuando corresponda a determinados archivos o tareas.

## Probar las instrucciones

Asigna al agente una incidencia pequeña y revisa la solicitud de incorporación de cambios resultante. Confirma que el código sigue las instrucciones y que no se han omitido pruebas o documentación.

[previous-lesson]: 0-prerequisites/
[next-lesson]: 2-cloud-agent/
