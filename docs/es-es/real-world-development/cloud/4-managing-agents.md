---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los ejercicios anteriores pediste al agente en la nube de Copilot que asumiera tres tareas independientes centradas en mejorar la experiencia de usuario y añadir funcionalidades. Aunque el agente está diseñado para funcionar de forma asincrónica y autónoma, sigue siendo importante supervisar esas tareas.

Dispones de varias herramientas para gestionar las tareas asignadas al agente en la nube, incluida [la página de agentes][agents-page] en GitHub.com. Desde este mission control puedes consultar todas las tareas de agentes que tienen solicitudes de incorporación de cambios abiertas. Puedes explorar las operaciones realizadas e incluso orientar una sesión en curso.

En esta lección:

- explorarás la página de agentes para supervisar las tareas del agente en la nube;
- dirigirás una sesión en curso para solicitar una funcionalidad adicional.

## Escenario

Después de asignar al agente la creación de un modo de alto contraste, el equipo consideró conveniente añadir también un modo claro. Como ya se estaba trabajando en actualizar los estilos del sitio y añadir controles de cambio de modo, parecía lógico incluir ambas funcionalidades. Debes dirigir el trabajo del agente para asegurarte de que añade un modo claro además del alto contraste.

## Revisar las tareas del agente en la nube de Copilot

Veamos el estado actual de todas las tareas asignadas al agente en la nube de Copilot.

1. Navega a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas, tanto en el panel principal como en el panel izquierdo. Deberías ver las tareas que has asignado a Copilot, como:
    - actualizar la documentación del código;
    - generar API para modificar juegos;
    - añadir un modo de alto contraste al sitio web.
3. Selecciona una de las tareas en ejecución. Revisa las operaciones realizadas por Copilot. Pueden incluir:
    - descargar el código del repositorio;
    - crear el entorno de Copilot;
    - configurar servidores MCP;
    - ejecutar los distintos pasos necesarios para completar la tarea asignada.

> [!NOTE]
> Los pasos exactos variarán según el estado del trabajo de Copilot y el enfoque que haya adoptado.

4. Observa también el panel de solicitudes de incorporación de cambios que aparece a la derecha. Esto permite consultar la solicitud y los archivos modificados para supervisar el trabajo.

## Dirigir al agente en la nube

Ahora que has visto las tareas activas, vamos a pedir a Copilot que incluya el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con la adición del modo de alto contraste. El título exacto variará según el nombre que utilice Copilot y el estado actual del trabajo.

    ![Sesión de accesibilidad en mission control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos, hasta que indique que ha terminado la configuración y ha empezado a trabajar. Lo sabrás cuando aparezcan mensajes similares a los siguientes.
3. En el cuadro de diálogo **Steer active session while Copilot is working**, añade la siguiente indicación:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura de pantalla de la tarea del agente en la nube en la página de agentes, con el cuadro de diálogo Steer active session while Copilot is working destacado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar la indicación.
5. Observa cómo Copilot reconoce la indicación y la incorpora a su flujo de trabajo.

## Dejar que Copilot haga su trabajo

Como antes, Copilot continuará trabajando en la tarea actualizada y incorporará la nueva solicitud a su flujo después de completar el paso concreto que estaba realizando cuando enviaste el mensaje.

Al igual que en los ejercicios anteriores, este proceso tardará varios minutos, así que es un buen momento para hacer una pausa y reflexionar sobre todo lo que has aprendido y explorado hasta ahora.

## Resumen y próximos pasos

Esta lección ha explorado la página de agentes de Copilot, tu centro de control para supervisar y orientar las tareas del agente en la nube de GitHub Copilot. Desde este mission control puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado e incluso redirigir tareas en curso para ajustar su alcance o proporcionar indicaciones adicionales.

Has explorado estos conceptos:

- mission control y la página de agentes para supervisar las tareas del agente en la nube;
- redirigir una sesión en curso para solicitar una funcionalidad adicional.

Mientras Copilot termina las funciones de accesibilidad, podemos centrarnos ahora en [iterar sobre las solicitudes de incorporación de cambios que creó][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
