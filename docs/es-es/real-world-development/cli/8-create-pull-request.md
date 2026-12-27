---
title: "Lección 8: Crear y fusionar el PR de la función"
description: "Revisa el filtrado, las instrucciones, la actualización de la skill, el perfil QA y las pruebas; después, crea un PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones, la actualización de la skill, el perfil de control de calidad y las pruebas están guardados en una misma rama. Es hora de revisarlos en conjunto y abrir un pull request. Tú mismo fusionaste el pull request (PR) de la puntuación con estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente dividiríamos la función, las actualizaciones de instrucciones, la actualización de la skill y el agente de control de calidad en varios PR. Para simplificar el taller, hemos mantenido todo el flujo de filtrado y calidad en una sola conversación y rama, y lo incluiremos en un único PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una fusión.
- inspeccionarás la función completa y las pruebas de verificación.
- crearás el PR de filtrado.
- habilitarás Agent Merge solo después de revisar los cambios y confirmarás la fusión del PR.

## Escenario

Durante el flujo de trabajo de filtrado, has usado Copilot para planificar, implementar y verificar una función. Ahora Tailspin Toys quiere automatizar el trabajo restante del PR y mantener el control de la autorización de fusión en manos del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo pendiente para incorporar un pull request. Cuando se activa, Copilot resuelve los bloqueos del PR: corrige los fallos de integración continua (CI), responde a los comentarios de revisión y vuelve a basar los cambios cuando sea necesario. Después, habilita la fusión automática de GitHub si la configuración del repositorio lo permite.

Hasta ahora, tú mismo has seleccionado **Merge pull request**. Agent Merge puede encargarse de esa responsabilidad. Revisa el trabajo y asegúrate de que está listo antes de activar Agent Merge.

## Usa Agent Merge para gestionar el PR

Después de crear el código, revisémoslo en conjunto, abramos el PR y dejemos que Agent Merge se encargue del resto.

1. Vuelve al codespace.
2. Abre el cuadro de diálogo del agente escribiendo `/agent`.
3. Selecciona **Default** en la lista y pulsa <kbd>Enter</kbd>.
4. Crea un PR con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua del PR. Cuando todas las comprobaciones se superen, lo fusionará.
7. Confirma que Copilot muestre un mensaje parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita las aprobaciones obligatorias, las reglas de protección de ramas, las colas de fusión, la configuración del repositorio ni los permisos que falten. Si el proceso se bloquea, lee el motivo indicado y completa manualmente la fusión revisada cuando el repositorio lo permita.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo: la generación de código, las pruebas y la verificación, y ahora el proceso de pull request. En esta lección:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de una fusión.
- has inspeccionado la función completa y las pruebas de verificación.
- has creado el PR de filtrado.
- has activado Agent Merge después de revisar los cambios y has confirmado la fusión.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para gestionar el contexto y los modelos, compartir sesiones y delegar trabajo opcionalmente en la nube.

## Recursos

- [Gestionar pull requests con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
