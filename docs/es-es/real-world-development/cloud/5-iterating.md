---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisar el trabajo

A lo largo de este laboratorio has trabajado con GitHub Copilot en varias tareas orientadas a mejorar la experiencia de usuario y añadir funcionalidades. Has pedido a Copilot que añada documentación al código, cree una función de juegos relacionados para que el equipo de diseño pueda iterar sobre ella e implemente funciones de accesibilidad, como los controles de modo de alto contraste y modo claro. Vamos a explorar los cambios de código y, si es necesario, proporcionar comentarios a Copilot para mejorar su trabajo.

### Escenario

Como hemos señalado varias veces, los fundamentos del diseño de software y de DevOps no cambian con la incorporación de inteligencia artificial generativa. Siempre debemos revisar el código generado y seguir nuestro proceso normal de DevOps. Con esa idea, revisaremos las sugerencias de GitHub Copilot para crear la documentación, la función de juegos relacionados y las funciones de accesibilidad antes de activar la revisión para el resto del equipo.

## Seguridad y el agente en la nube de GitHub Copilot

Como el agente en la nube de Copilot realiza sus tareas de forma asincrónica y sin supervisión directa, existen determinadas restricciones de seguridad para garantizar que todo siga siendo seguro. Estas incluyen:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura **únicamente** a la rama que utilizará para el código.
- El agente en la nube se ejecuta dentro de GitHub Actions, donde crea un entorno separado y temporal en el que trabajar.
- Cualquier flujo de trabajo de GitHub Actions requiere la aprobación de una persona antes de poder ejecutarse.
- [El acceso a recursos externos está limitado de forma predeterminada](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisar la documentación generada

Empecemos explorando la primera solicitud de incorporación de cambios que creó el agente en la nube de GitHub Copilot: añadir documentación al código. Realizarás esta tarea mediante la interfaz estándar de solicitudes de incorporación de cambios de GitHub.com.

> [!NOTE]
> Al explorar la solicitud de incorporación de cambios, es posible que veas una advertencia de que GitHub Copilot está bloqueado por un firewall. Esto **es esperado**, ya que Copilot tiene acceso limitado a recursos externos de forma predeterminada, incluidas las llamadas a servidores MCP externos. Si lo deseas, puedes [personalizar o desactivar el firewall del agente en la nube de Copilot][agent-firewall].

1. Vuelve a tu repositorio en github.com.
2. Selecciona **Pull Requests** para abrir la lista de solicitudes de incorporación de cambios.
3. Abre la solicitud cuyo título sea algo parecido a **Add missing documentation** o un título más descriptivo.

> [!NOTE]
> Si Copilot todavía está trabajando en la tarea, la solicitud de incorporación de cambios contendrá la etiqueta **[WIP]**. En ese caso, espera a que Copilot termine el trabajo. Puede tardar unos minutos, así que puedes hacer una pausa o reflexionar sobre todo lo que has aprendido hasta ahora.

4. Cuando la solicitud esté lista, selecciona la pestaña **Files changed** y revisa los cambios.

    ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Explora el código recién actualizado, que incluye los comentarios TSDoc y otra documentación creados. Los cambios exactos variarán.

    Al revisar las modificaciones, busca comentarios TSDoc, convenciones de TypeScript y cabeceras de comentario. Proceden de los archivos de instrucciones personalizados que revisaste al comienzo del ejercicio 2.

6. Cuando hayas revisado las actualizaciones y todo parezca correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador de que algunos flujos de trabajo esperan aprobación.
8. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobación y ejecución de flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Deberías ver que los flujos de trabajo pasan a la cola en la sección de comprobaciones de la solicitud de incorporación de cambios. Si todo va bien, las comprobaciones del proyecto deberían superar la única aplicación Astro. Esto puede tardar unos minutos.

## Solicitar cambios a GitHub Copilot

Trabajar con Copilot en una solicitud de incorporación de cambios no es una comunicación unidireccional. También puedes etiquetar a Copilot en comentarios —como harías con otros miembros del equipo— dentro de la solicitud o en comentarios en línea del código. Copilot verá esos comentarios y iniciará una nueva sesión para abordarlos. Debido a los resultados no deterministas, no podemos proporcionar un texto prescriptivo de lo que debes solicitar. Algunas ideas de cambios que puedes pedir a Copilot incluyen:

- añadir cabeceras de comentario al principio de cada archivo de código con una breve descripción de su función;
- añadir comentarios TSDoc a archivos de TypeScript y Astro;
- crear un README con una descripción de la estructura de la aplicación Astro.

1. Añade un comentario en el que solicites un cambio en la documentación generada y etiqueta a **@copilot**, como harías con cualquier usuario. Utiliza una de las ideas anteriores u otra sugerencia sobre documentación que te gustaría ver en el código.
2. Selecciona **View Session** para observar cómo Copilot realiza el trabajo. Verás que inicia una nueva sesión para aplicar las actualizaciones.
3. Puedes seleccionar **Back to pull request** para volver a la solicitud de incorporación de cambios.

    ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot haya completado los cambios, verás una nueva confirmación en la solicitud.
5. Selecciona la pestaña **Files changed** para revisar los cambios.

Puedes seguir iterando hasta que estés satisfecho. Cuando lo estés, convierte la solicitud de borrador a lista para revisión y combínala en la rama principal.

![Convertir la solicitud en lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisar la función de juegos relacionados

Volvamos a la solicitud de incorporación de cambios que creó Copilot para resolver la incidencia sobre mostrar juegos relacionados en la página de detalles del juego.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la solicitud cuyo título sea parecido a **Show related games on the game details page** o un título más descriptivo.
4. Selecciona la pestaña **Files changed** para revisar el código generado.
5. Cuando hayas revisado las actualizaciones y todo parezca correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
6. Deberías ver un indicador de que algunos flujos de trabajo esperan aprobación.
7. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobación y ejecución de flujos de trabajo](../../../_images/shared-approve-workflows.png)

8. Deberías ver que los flujos de trabajo pasan a la cola en la sección de comprobaciones de la solicitud. Si todo va bien, las comprobaciones del proyecto deberían superar la única aplicación Astro. Esto puede tardar unos minutos.
9. **Opcional:** también puedes cambiar a esta rama en tu codespace para realizar una prueba manual de la función de juegos relacionados. Navega a tu codespace, abre el terminal y ejecuta los comandos siguientes (sustituye `<branch-name>` por el nombre de la rama que creó Copilot, por ejemplo **copilot/fix-8**):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

¡Copilot ha creado la función de juegos relacionados! Como antes, puedes trabajar de forma iterativa con el agente en la nube de Copilot para solicitar actualizaciones. Por ejemplo, puedes pedir que se ajuste cuántos juegos relacionados se muestran o que se añadan cabeceras de comentario y comentarios TSDoc (recuerda que esta tarea se asignó **antes** de actualizar las instrucciones personalizadas). Como antes, puedes hacerlo añadiendo un comentario nuevo en la pestaña **Conversation**, que Copilot verá para iniciar una nueva sesión.

## Revisar las funciones de accesibilidad

Por último, vamos a revisar las funciones de accesibilidad implementadas mediante el agente personalizado de accesibilidad. Esta solicitud debe incluir tanto el modo de alto contraste asignado en el ejercicio 3 como el modo claro solicitado desde mission control en el ejercicio 4.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la solicitud cuyo título sea parecido a **Add high contrast mode to website** o un título más descriptivo.

> [!NOTE]
> Si Copilot todavía está trabajando en la tarea, la solicitud de incorporación de cambios contendrá la etiqueta **[WIP]**. En ese caso, espera a que Copilot termine el trabajo. Puede tardar unos minutos.

4. Selecciona la pestaña **Files changed** para revisar el código generado.
5. Revisa la implementación, prestando especial atención a:
   - los componentes de interfaz del control para cambiar entre modos;
   - el uso de almacenamiento local para conservar las preferencias del usuario;
   - los cambios de CSS o estilos para los modos de alto contraste y claro;
   - los atributos de accesibilidad (etiquetas ARIA, navegación con el teclado, etc.);
   - cualquier código JavaScript o TypeScript que gestione el cambio de modo.

6. Cuando hayas revisado las actualizaciones y todo parezca correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador de que algunos flujos de trabajo esperan aprobación.
8. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobación y ejecución de flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Deberías ver que los flujos de trabajo pasan a la cola en la sección de comprobaciones de la solicitud. Si todo va bien, las comprobaciones del proyecto deberían superar la única aplicación Astro. Esto puede tardar unos minutos.
10. **Opcional:** puedes cambiar a esta rama en tu codespace para probar manualmente las funciones de accesibilidad. Navega a tu codespace, abre el terminal y ejecuta los comandos siguientes (sustituye `<branch-name>` por el nombre de la rama creada por Copilot):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Después, inicia la aplicación y prueba los controles de modo de alto contraste y modo claro en el navegador para confirmar que funcionan como se espera y se conservan al volver a cargar la página.

Observa cómo el agente personalizado de accesibilidad ayudó a orientar a Copilot para implementar estas funciones siguiendo las prácticas recomendadas de accesibilidad. Si encuentras alguna cuestión o mejora relacionada con la accesibilidad, puedes etiquetar a **@copilot** en un comentario para solicitar actualizaciones, igual que hiciste con las solicitudes anteriores.

## Ejercicio opcional: sigue delegando

El agente en la nube funciona mejor cuando puedes entregar elementos reales del backlog y dedicar tu atención a otra cosa. Para adquirir el hábito, crea algunas incidencias más en tu repositorio y asígnalas a Copilot. Algunas ideas:

- crear un formulario de interés de patrocinadores en la página de detalles del juego;
- implementar paginación en la lista de juegos;
- añadir validación de entrada y gestión de errores a los ayudantes de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. A lo largo de estas lecciones:

- **inspeccionaste los archivos de instrucciones personalizadas incluidos en este repositorio** para ver después su efecto en el resultado del agente en la nube;
- **asignaste incidencias al agente en la nube de Copilot** y observaste cómo configuraba su entorno, planificaba y ejecutaba el trabajo de forma asincrónica;
- **creaste y utilizaste un agente personalizado** de accesibilidad para añadir controles de modo de alto contraste y modo claro;
- **utilizaste la página de agentes de Copilot como mission control** para supervisar y dirigir la sesión de accesibilidad mientras estaba en curso;
- **revisaste e iteraste sobre las solicitudes de incorporación de cambios del agente en la nube**, etiquetando a `@copilot` para solicitar cambios y aprobar flujos de trabajo.

## Revisión y próximos pasos

Has completado el recorrido del agente en la nube. Si quieres seguir explorando, los otros recorridos complementan lo que has practicado aquí:

- 🖥️ **[Recorrido de VS Code](../../vscode/)**: explora el modo agente de Copilot Chat y la integración con MCP directamente desde el IDE.
- 💻 **[Recorrido de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades de agente, un agente personalizado de QA, Playwright MCP, Agent Merge y un puente opcional `/delegate` hacia el agente en la nube.

En tu propio repositorio, prueba estas ideas:

- asigna al agente en la nube una incidencia de refactorización o cobertura de pruebas;
- crea un agente personalizado para otro ámbito;
- configura `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas del flujo de configuración del agente en la nube de Copilot][cloud-agent-best-practices]
- [Configurar el firewall del agente en la nube de Copilot][agent-firewall]

---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
