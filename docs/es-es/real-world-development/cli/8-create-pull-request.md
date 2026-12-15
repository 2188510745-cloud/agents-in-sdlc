---
title: "Lección 8 - Crear y combinar la solicitud de incorporación de cambios"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas, y luego crea una solicitud de incorporación de cambios y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de instrucciones, la actualización de la habilidad, el perfil de aseguramiento de la calidad y las pruebas están guardados en una rama. Es el momento de revisarlos juntos y abrir una solicitud de incorporación de cambios. Ya combinaste tú la solicitud de valoración por estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la función, las actualizaciones de instrucciones, la actualización de la habilidad y el agente de QA en varias solicitudes de incorporación de cambios. Para simplificar el taller, hemos mantenido todo el flujo de filtrado y calidad en una conversación y una rama, y todo ese trabajo se incorpora a esta solicitud.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de combinación;
- inspeccionarás el cambio completo de la función y las evidencias de verificación;
- crearás la solicitud de incorporación de cambios del filtrado;
- habilitarás Agent Merge solo después de la revisión y confirmarás que se ha combinado.

## Escenario

A lo largo del flujo de filtrado has utilizado Copilot para planificar, implementar y verificar una función. Tailspin Toys quiere automatizar el resto del trabajo de la solicitud de incorporación de cambios y, al mismo tiempo, mantener la autorización de combinación bajo el control del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo necesario para integrar una solicitud de incorporación de cambios. Al habilitarlo, Copilot aborda los elementos que bloquean la solicitud: corrige las comprobaciones fallidas de integración continua, responde a los comentarios de revisión y vuelve a aplicar cambios si hace falta. Después habilita la combinación automática de GitHub cuando la configuración del repositorio lo permite.

Hasta ahora, tú seleccionabas **Merge pull request**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide si está listo antes de habilitarlo.

## Utilizar Agent Merge para gestionar la solicitud

Con todo el código creado, vamos a revisarlo conjuntamente, crear la solicitud y permitir que Agent Merge gestione el resto del proceso.

1. Vuelve a tu codespace.
2. Abre el cuadro de diálogo del agente introduciendo `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una solicitud nueva con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot seguirá el proceso de integración continua de la solicitud. Cuando todo haya terminado correctamente, realizará la combinación.
7. Comprueba que aparezca un mensaje de Copilot parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita las aprobaciones obligatorias, la protección de ramas, las colas de combinación, la configuración del repositorio ni los permisos ausentes. Si está bloqueado, lee la razón indicada y completa la combinación manualmente cuando tu repositorio lo permita.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo, incluida la generación de código, las pruebas y validaciones, y ahora el proceso de solicitudes de incorporación de cambios. Has:

- aprendido qué es Agent Merge y cómo automatiza el ciclo de combinación;
- inspeccionado el cambio completo de la función y las evidencias de verificación;
- creado la solicitud de incorporación de cambios del filtrado;
- habilitado Agent Merge solo después de la revisión y confirmado que se ha combinado.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para gestionar el contexto, los modelos, el uso compartido y la delegación opcional al agente en la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
