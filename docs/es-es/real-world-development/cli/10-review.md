---
title: "Lección 10: Resumen y siguientes pasos"
description: "Repasa el flujo de trabajo de Copilot CLI, los dos pull requests, las personalizaciones reutilizables y los recursos adicionales."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has usado GitHub Copilot CLI en un flujo de trabajo continuo para Tailspin Toys. En concreto:

- has preparado un codespace, instalado Copilot CLI, explorado el proyecto y localizado la incidencia de filtrado del backlog.
- has añadido puntuaciones con estrellas, has revisado el resultado en un navegador reenviado y has fusionado manualmente tu primer pull request (PR).
- has empezado desde la incidencia de filtrado, has definido el enfoque en el modo Plan, has creado la función con Autopilot y has revisado el código en modo Interactive.
- has orientado al agente mediante instrucciones personalizadas, has actualizado la skill existente `quality-checks` y la has usado para ejecutar pruebas unitarias, lint y comprobaciones de tipos.
- has añadido el servidor Playwright Model Context Protocol (MCP) y lo has usado para probar el filtrado en un navegador real.
- has creado y seleccionado un agente personalizado de control de calidad para evaluar los requisitos, la cobertura, los resultados de la skill y las pruebas en el navegador.
- has revisado todo el cambio de filtrado y autorizado Agent Merge para el PR de la función.
- has explorado comandos de barra para gestionar el contexto, los modelos y las sesiones, y para delegar trabajo opcionalmente en la nube.

## Qué has publicado

El taller tiene dos hitos de PR, cada uno en una rama independiente creada a partir de `main` actualizado:

1. **Puntuaciones con estrellas:** muestra en las tarjetas de juegos el `starRating` existente y un estado explícito para los juegos sin puntuación.
2. **Filtrado y flujo de calidad:** implementa filtros, actualiza las instrucciones y las aplica a la función, personaliza el informe de `quality-checks`, crea un perfil de control de calidad e incluye las pruebas relacionadas.

Desde la planificación del filtrado hasta la apertura del PR, has usado la misma conversación y rama. El taller reúne ese trabajo en un solo PR para simplificar el proceso.

## Distintos tipos de verificación

Has comprobado el código de varias formas: con pruebas automatizadas, con una inspección propia en el navegador y con la exploración del navegador de Copilot mediante MCP. La skill `quality-checks` ejecutó las pruebas unitarias, lint y comprobaciones de tipos, y las incluyó en el informe nuevo. El agente de control de calidad reunió esos resultados con la revisión de requisitos y cobertura de pruebas antes de crear el PR.

Las pruebas añadidas deben cubrir carencias reales; puede ser correcto que una ejecución de control de calidad no necesite nuevas pruebas. Revisa el código y las pruebas antes de autorizar la fusión, y actualiza las pruebas pertinentes después de cualquier cambio.

## Prácticas recomendadas

El contexto y las herramientas que proporcionas a Copilot influyen en su trabajo. En este taller has actualizado instrucciones, personalizado una skill, creado un perfil de control de calidad y configurado un servidor MCP. Reutiliza esas personalizaciones entre conversaciones y ajústalas a las necesidades del equipo. Las instrucciones definen estándares, las skills describen tareas repetibles, los agentes personalizados establecen roles especializados y los servidores MCP conectan herramientas externas. Revisa los cambios y los resultados de las herramientas, no solo el resumen del agente.

Elige el **modo y el modelo** según la tarea. Usa **Plan** para definir el enfoque antes de empezar, **Interactive** para mantener el control en cambios concretos y **Autopilot** para tareas bien delimitadas. Elige un modelo más rápido para ediciones rutinarias y uno más potente para trabajos complejos.

El contexto sigue siendo tan importante como la infraestructura. Una descripción clara de *qué* quieres crear, *por qué* y *cómo* cambia de manera significativa el resultado.

## Más cosas que puedes explorar

Ya has completado el flujo de trabajo principal. También puedes probar algunas funciones de CLI:

- `/review` para pedir al agente de revisión de código que analice los cambios.
- `/rubber-duck` para hablar de un problema y obtener otro punto de vista.
- `/fleet` para coordinar subtareas independientes en paralelo.
- `/worktree` para aislar otra tarea.
- `/delegate` para enviar una tarea al agente en la nube de Copilot.

## Siguientes pasos

La mejor forma de mejorar con cualquier herramienta es seguir usándola. Úsala con código de producción, proyectos personales o esa pequeña aplicación que llevas años queriendo crear. Comparte lo que aprendas con el equipo y aprende de sus experiencias. Y, como siempre, explora la documentación.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente en la nube de Copilot][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar pull requests con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
