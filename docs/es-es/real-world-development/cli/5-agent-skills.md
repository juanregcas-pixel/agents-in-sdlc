---
title: "Lección 5: Personalizar las habilidades de Copilot"
description: "Añade una skill personalizada para verificar cambios de código y aprende cómo descubre Copilot las skills del repositorio."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Las skills personalizadas de Copilot enseñan a los agentes a gestionar flujos de trabajo repetibles con instrucciones y scripts reutilizables. Se guardan en `.github/skills/`, donde los agentes pueden descubrirlas automáticamente.

En esta lección, añadirás una skill `quality-checks` que ejecute comprobaciones de lint, TypeScript y Vitest para los archivos de código modificados. La skill enseña a Copilot a ejecutar las comprobaciones correctas, resolver los errores y volver a ejecutarlas hasta que todas pasen.

En esta lección:

- crearás una skill `quality-checks` reutilizable.
- ejecutarás la skill en la sesión actual y comprobarás cómo la selecciona Copilot.
- confirmarás que el agente ejecuta las comprobaciones correctas para el código que ha cambiado.

## Escenario

Copilot puede generar código funcional, pero el equipo necesita que cada cambio cumpla los mismos estándares de calidad antes de crear un pull request. Una skill reutilizable captura esas comprobaciones una sola vez, para que cualquier agente del repositorio pueda aplicarlas de forma coherente.

## Crea una skill de calidad

Una skill vive en su propio directorio, con un `SKILL.md` que define el procedimiento. Las instrucciones de la skill se cargan cuando Copilot decide que son pertinentes para la tarea.

1. Crea una rama de función y vuelve a la conversación guardada de la función:

   ```plaintext
   /branch add-quality-checks
   /resume
   ```

2. Pide a Copilot que cree la skill:

   ```plaintext
   Create a reusable `quality-checks` skill at `.github/skills/quality-checks/SKILL.md`. It must instruct any coding agent to review the changed code files against the project's quality standards, run the lint, TypeScript, and Vitest checks for those files, fix any failures it finds, and repeat the checks until they pass. Include the exact project command names to use, and make sure the skill fits GitHub's custom agent skills format.
   ```

3. Copilot crea el archivo de la skill. Cuando termine, inspecciónalo para asegurarte de que define los comandos y el proceso iterativo.
4. Confirma que la skill está en la ubicación correcta:

   ```plaintext
   /!ls -R .github/skills/quality-checks
   ```

   La salida debería mostrar `SKILL.md`.

## Usa la skill

Las skills no necesitan invocarse manualmente cada vez. Cuando el trabajo se ajuste a la descripción de la skill, Copilot la carga automáticamente.

1. Pide a Copilot que compruebe la calidad del cambio actual:

   ```plaintext
   Use the quality-checks skill to validate the changed code files in this branch. Fix any failures and rerun the checks until they pass.
   ```

2. Copilot debería reconocer que la skill es pertinente, cargarla y ejecutar las comprobaciones definidas en ella.
3. Si las comprobaciones detectan errores, revisa las correcciones propuestas antes de que Copilot las aplique.

> [!NOTE]
> Copilot CLI también admite la carga explícita de skills mediante el comando `/skills`. Puedes usarlo para ver las skills disponibles o recargar skills después de modificarlas.

## Resumen y siguientes pasos

¡Enhorabuena! En esta lección:

- has creado una skill `quality-checks` reutilizable.
- has ejecutado la skill en la sesión actual y comprobado cómo la selecciona Copilot.
- has confirmado que el agente ejecuta las comprobaciones correctas para el código que ha cambiado.

A continuación, [conectarás un servidor MCP de Playwright][next-lesson] para que el agente pueda ejecutar la aplicación y verificar los cambios visualmente.

## Recursos

- [Acerca de las skills de agente personalizadas][about-agent-skills]
- [Usar skills para ampliar agentes de Copilot][using-agent-skills]
- [Crear skills de agente personalizadas][creating-agent-skills]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[about-agent-skills]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[using-agent-skills]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/use-skills
[creating-agent-skills]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-skills
