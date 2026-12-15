---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Explora los modos de agente: utiliza Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia e Interactive para revisar y verificar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Comenzamos añadiendo una función pequeña al proyecto. Los cambios mayores requieren un proceso más sólido. Por suerte, la aplicación GitHub Copilot está diseñada para adaptarse al flujo existente de una organización y garantizar que creemos las cosas adecuadas de la manera adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso de desarrollo típico dirigido por agentes: comenzarás a partir de una incidencia para generar una función nueva, comprobarás que el código es válido y que la función se comporta como se espera y, finalmente, la combinarás correctamente en el proyecto.

> [!NOTE]
> Utilizarás la misma sesión mientras avanzas por el flujo de trabajo de la función. Normalmente tendrías sesiones o solicitudes de incorporación de cambios distintas para los diferentes tipos de archivo, pero tomaremos un atajo para centrarnos en los conceptos principales.

Al comenzar, en esta lección:

- iniciarás una sesión de agente nueva desde una incidencia de GitHub;
- definirás los requisitos en el modo **Plan**;
- implementarás la función nueva con el modo **Autopilot**;
- revisarás el código;
- validarás manualmente la función en un lienzo de navegador.

A medida que continúes con la función, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente quality-checks, añadirás validación mediante MCP, crearás un agente de QA y abrirás la solicitud de incorporación de cambios de la función.

## Escenario

El catálogo de Tailspin Toys crece y los visitantes necesitan acotar los juegos por categoría y editorial. La incidencia del backlog describe la función, pero detalles como la combinación de categorías requieren acuerdo antes de programar. Utilizarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación limitada con Autopilot.

## Contexto

La incorporación de agentes de programación con IA al flujo de desarrollo no cambia los fundamentos. Si acaso, los hace todavía más importantes. La mayoría de los desarrolladores sigue un flujo parecido a este:

1. Abrir una incidencia registrada con los detalles del trabajo.
2. Crear un plan de lo que hay que desarrollar.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios.
7. Cuando el código haya sido revisado y el proceso de integración continua haya tenido éxito, combinarlo.

> [!NOTE]
> Los detalles concretos variarán según el equipo y la organización, pero la mayoría será una variación del proceso anterior.

Si te ciñes a este enfoque estándar, te aseguras de que el código generado por IA cumpla los requisitos establecidos y pase el mismo proceso de revisión que el código escrito a mano.

## Modos de sesión

El **modo de sesión** controla el grado de autonomía del agente. Puedes configurarlo desde el menú desplegable situado debajo del cuadro de indicaciones y cambiarlo en cualquier momento:

- **Interactive**: tú y el agente trabajáis juntos. El agente propone cambios y espera tus indicaciones antes de continuar.
- **Plan**: el agente crea primero un plan. Tú lo revisas y apruebas antes de que el agente lo ejecute.
- **Autopilot**: el agente trabaja con autonomía total: escribe código, ejecuta pruebas e itera sin esperar indicaciones.

Empieza en el modo Plan, revisa el plan y utiliza Autopilot para implementarlo.

## Iniciar una sesión desde la incidencia

Confirma que la solicitud de incorporación de cambios de las valoraciones por estrellas está combinada y que tu rama local `main` está actualizada antes de comenzar.

1. En **Sessions** de la barra lateral, selecciona la carpeta del repositorio Tailspin Toys y, después, **Issues** en la navegación superior del repositorio. Abre **Allow users to filter games by category and publisher**. Esta incidencia ya está creada; no hace falta crear otra.
2. Selecciona **New session** y elige un **new working tree** basado en la rama `main` actualizada.

    ![Vista de una incidencia en la aplicación GitHub Copilot con una flecha que señala el botón New session](../../../_images/app-new-session-from-issue.png)

3. Confirma que la incidencia está adjunta a la sesión y selecciona **Plan** en el selector de modo.

> [!NOTE]
> Si Node.js o npm no se encuentran, pide al agente que ejecute `node --version` y `npm --version`. Si funcionan en tu terminal pero no en la sesión, comprueba la variable PATH de la aplicación o la configuración del gestor de versiones y, después, cierra por completo la aplicación y vuelve a abrirla. Repite la operación y las comprobaciones fallidas; no reinstales npm solo porque el agente no pueda encontrarlo.

## Planificar la función de filtrado

La planificación te permite revisar el enfoque antes de que Copilot escriba código. Como has iniciado la sesión desde la incidencia, Copilot ya tiene la solicitud de la función como contexto. Envía:

```plaintext
Build this feature.
```

Responde a las preguntas de Copilot y compara el plan con los criterios de aceptación de la incidencia. Comprueba que incluye el filtrado por categoría y editorial, controles accesibles, cambios en el acceso a datos y pruebas. Debate cualquier comportamiento poco claro, como cómo se combinan varias categorías o qué ocurre cuando no coincide ningún juego.

El plan debe incluir lint, pruebas unitarias, pruebas E2E y comprobaciones de tipos mediante las herramientas existentes del proyecto. Céntrate en implementar y probar el filtrado; crearás la solicitud después de completar el flujo de calidad. Pide cambios en el plan antes de aprobarlo y conserva la URL de la incidencia y las aclaraciones acordadas para la validación posterior.

## Aprobar explícitamente Autopilot

Cuando estés conforme con el plan, selecciona **Approve and implement this plan** o la opción equivalente de tu versión. Comprueba el modo activo en lugar de suponer que la aprobación lo cambia. Confirma que el indicador muestra **Autopilot**.

¡Copilot comenzará a trabajar en la implementación! Verás cómo itera, sigue el plan establecido, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación inmediatamente, así que revisa primero el plan. Si Copilot informa de dependencias ausentes o un conflicto de puerto, resuelve el problema de configuración antes de considerar completas las comprobaciones. Detén solo los servidores que hayas iniciado.

## Revisar y verificar la implementación

Cuando se haya generado el código, debes revisarlo antes de combinarlo, igual que cualquier otro código. Revisaremos el código y ejecutaremos el sitio para comprobar que todo tenga el aspecto correcto.

1. Abre **Changes** e inspecciona la implementación del filtrado y las pruebas.
2. Compara el resultado con la incidencia y las aclaraciones aprobadas, incluidas las combinaciones de varias categorías y editoriales. Comprueba que los cambios siguen las instrucciones existentes del repositorio.
3. Inspecciona los resultados de lint, las pruebas unitarias, las pruebas E2E y la comprobación de tipos. Una comprobación omitida no cuenta como superada.
4. Resuelve los errores y vuelve a ejecutar las comprobaciones afectadas antes de aceptar la implementación. La configuración E2E de Playwright compila y sirve una vista previa y puede reutilizar un servidor local; asegúrate de que el servidor probado pertenezca a este worktree y no a una lección anterior.

## Explorar la nueva funcionalidad

Vale, el código parece correcto, pero ¿funciona? Iniciemos la aplicación como antes y abramos el sitio en un lienzo de navegador.

1. Utiliza la indicación siguiente para pedir a Copilot que inicie la aplicación y abra la página en el lienzo de navegador:

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. En unos instantes, la aplicación se iniciará y se abrirá una ventana de navegador dentro de la aplicación Copilot.
3. Selecciona una categoría y confirma que los resultados coinciden. Borra el filtro y, después, selecciona una editorial y confirma que los resultados coinciden.
4. Combina los filtros de categoría y editorial y compara los resultados con la incidencia y el plan aprobado. Si se admiten varias categorías, verifica el comportamiento acordado para las combinaciones.
5. Prueba una combinación sin juegos coincidentes y comprueba el estado vacío. Borra o restablece los filtros y confirma que vuelve la lista completa.
6. Cuando termines, pide a Copilot que detenga el servidor de desarrollo iniciado para esta sesión con la indicación siguiente:

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## Conservar esta sesión para las siguientes lecciones

Todavía no crees ni combines la solicitud de incorporación de cambios del filtrado. Conserva esta sesión, este worktree y esta rama para las lecciones 4 a 8. A continuación, aplicarás instrucciones personalizadas al código del filtrado y después añadirás las mejoras de habilidad y QA antes de crear y combinar la solicitud conjunta en la lección 8. Puedes dejar la sesión inactiva después de detener el servidor de desarrollo y volver a ella para la siguiente lección.

## Resumen y próximos pasos

Has utilizado distintos modos de agente para crear y revisar una función. En esta lección:

- iniciaste una sesión de agente nueva desde una incidencia de GitHub;
- definiste los requisitos en el modo **Plan**;
- implementaste la función nueva con el modo **Autopilot**;
- revisaste el código;
- validaste manualmente la función en un lienzo de navegador.

A continuación, profundizaremos un poco más en cómo se genera el código y nos aseguraremos de que siga las prácticas documentadas mediante el [uso de instrucciones personalizadas][next-lesson].

## Recursos

- [Trabajar con sesiones de agente en la aplicación GitHub Copilot][agent-sessions]

[next-lesson]: ../4-custom-instructions/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
