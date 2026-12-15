---
title: "Lección 8 - Crear y combinar la solicitud de incorporación de cambios"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas, y después crea una solicitud y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La implementación del filtrado, las actualizaciones de instrucciones, la actualización de la habilidad, el perfil de aseguramiento de la calidad y las pruebas están guardados en una sola rama. Es el momento de revisarlos juntos y abrir una solicitud de incorporación de cambios. Ya combinaste tú la solicitud de valoración por estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la función, las actualizaciones de instrucciones, la actualización de la habilidad y el agente de QA en varias solicitudes de incorporación de cambios. Para simplificar el taller, has mantenido todo el flujo de filtrado y calidad en una sesión y una rama, y todo ese trabajo se incorpora a esta solicitud.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de combinación;
- inspeccionarás la solicitud completa de la función y las evidencias de verificación;
- autorizarás Agent Merge solo después de la revisión y confirmarás que la solicitud se ha combinado.

## Escenario

A lo largo del flujo de filtrado has utilizado Copilot para planificar, implementar y verificar una función. Tailspin Toys quiere automatizar el resto del trabajo de la solicitud y mantener la autorización de combinación bajo el control del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para integrar una solicitud de incorporación de cambios en la aplicación GitHub Copilot. Cuando lo habilitas, la sesión de la aplicación lee la solicitud, resuelve lo que la bloquea —corrigiendo comprobaciones fallidas de integración continua, respondiendo a comentarios de revisión y reorganizando la base cuando hace falta— y la combina en cuanto GitHub lo permite. Se ejecuta en segundo plano, continúa si reinicias la aplicación y se desactiva cuando la solicitud se combina.

Hasta ahora has seleccionado tú **Merge pull request**. Agent Merge puede asumir esa responsabilidad, pero su capacidad para editar código y combinar todavía necesita tu autorización explícita. Revisa las acciones permitidas y el trabajo antes de conceder permiso para combinar.

## Utilizar Agent Merge para gestionar la solicitud

Con todo el código creado y revisado, vamos a permitir que Agent Merge gestione el proceso.

1. Utiliza el selector de agentes y selecciona **Default agent**.
2. Selecciona el menú desplegable junto a **Create PR**.
3. Selecciona **Agent Merge**. El botón cambiará a **Agent Merge**.
4. Selecciona el botón **Agent Merge** para iniciar el proceso. Solo elegir la opción del menú desplegable no inicia el proceso.

El proceso de Agent Merge se pone en marcha. Realizará estas acciones:

- crear la solicitud de incorporación de cambios con un título y una descripción;
- si iniciaste la sesión con una incidencia, incluir una referencia a ella en el cuerpo de la descripción;
- reorganizar o gestionar posibles conflictos de combinación con la rama de destino;
- supervisar el proceso de CI para garantizar que todas las comprobaciones sean correctas;
- supervisar la solicitud por si hay comentarios de otros desarrolladores o de la revisión de código de Copilot y realizar las actualizaciones necesarias;
- combinar automáticamente la solicitud, de forma opcional, cuando todo haya terminado correctamente.

Vamos a permitir que Agent Merge combine la solicitud cuando todo haya pasado.

5. Revisa las diferencias y las evidencias de verificación antes de conceder permiso para combinar.
6. Selecciona el menú desplegable junto a **Agent Merge**.
7. Comprueba que haya una marca junto a **Merge pull request**.
8. Pide explícitamente al agente que realice la combinación:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Sigue el progreso y resuelve los bloqueos indicados. Confirma que el estado de la solicitud sea **Merged** antes de continuar; habilitar el permiso de combinación o tener un agente en ejecución no confirma que la combinación haya terminado.

> [!IMPORTANT]
> Agent Merge no evita las protecciones del repositorio ni los permisos ausentes. Resuelve esos bloqueos antes de continuar.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo, incluida la generación de código, las pruebas y la validación, y ahora también el proceso de solicitudes de incorporación de cambios. Has:

- aprendido qué es Agent Merge y cómo automatiza el ciclo de combinación;
- inspeccionado la solicitud completa de la función y las evidencias de verificación;
- autorizado Agent Merge solo después de la revisión y confirmado que la solicitud se ha combinado.

A continuación, [utilizarás un lienzo existente y crearás un lienzo de clasificación][next-lesson] para explorar una forma más completa de revisar, planificar y visualizar el trabajo con el agente.

## Recursos

- [Gestionar incidencias y solicitudes de incorporación de cambios con la aplicación GitHub Copilot][managing-issues-prs]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
