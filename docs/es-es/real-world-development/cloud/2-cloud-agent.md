---
title: "Ejercicio 2 - Agente en la nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Es probable que pocas organizaciones, si es que alguna, no tengan problemas de deuda técnica. Puede tratarse de incidencias de seguridad sin resolver, código heredado que necesita actualizaciones o solicitudes de funciones que llevan tiempo en el backlog porque simplemente no había tiempo para implementarlas. El agente en la nube de GitHub Copilot está diseñado para realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Cuando el agente termina su trabajo, genera una solicitud de incorporación de cambios en borrador lista para que un desarrollador la revise. Esto permite delegar tareas tediosas y acelerar el desarrollo, además de liberar a los desarrolladores para que se concentren en tareas de mayor alcance.

Explorarás los siguientes aspectos con el agente en la nube de Copilot:

- personalizar el entorno para generar código;
- garantizar que las operaciones se realicen de forma segura;
- comprender la importancia de definir correctamente el alcance de las incidencias;
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys tiene deuda técnica que le gustaría resolver. Las empresas contratadas inicialmente para crear la primera versión del sitio dejaron la documentación en un estado poco adecuado —y, al verlo, comprobarás que prácticamente no existe. Como primer paso, quieren que se añadan comentarios TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño quiere mejorar la forma de descubrir juegos. Les gustaría que la página de detalles de cada juego mostrara otros juegos relacionados: títulos de la misma categoría, para que los usuarios puedan seguir navegando. Todavía no necesitan una implementación pulida: quieren algo que puedan utilizar para probar la aceptación de la experiencia de usuario. Esto es actualmente un bloqueador, pero hay otras incidencias con mayor prioridad.

Ambos son ejemplos de tareas que podrían posponerse indefinidamente y que resultan adecuadas para asignar al agente en la nube de Copilot. El agente podrá trabajar en ellas de forma asincrónica y permitirá al desarrollador centrarse en otras tareas antes de volver para revisar el trabajo de Copilot y comprobar que todo es correcto.

## Presentación del agente en la nube de GitHub Copilot

[El agente en la nube de GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano, de forma similar a un desarrollador humano. Al igual que con un compañero humano, puedes hacerlo de varias maneras, como [asignar una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Cuando se asigna, Copilot crea una solicitud de incorporación de cambios en borrador para seguir el progreso, configura un entorno y comienza a trabajar en la tarea. Puedes consultar la sesión de Copilot mientras esté en curso o después de que haya terminado. Cuando esté listo para que revises la solución propuesta, te etiquetará en la solicitud de incorporación de cambios.

## La importancia de unas instrucciones bien delimitadas

No hay magia en GitHub Copilot: no puedes omitir el análisis. Incluso las operaciones que parecen sencillas adquieren complejidad al profundizar en ellas, así que [ten cuidado al delimitar las tareas del agente en la nube][cloud-agent-best-practices]. Trátalo como a un compañero de programación con inteligencia artificial: trabaja por etapas, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian con la incorporación de inteligencia artificial generativa.

## Instrucciones personalizadas en este repositorio

Los ejercicios anteriores introdujeron las instrucciones personalizadas y explicaron cómo orientan a Copilot. Si ya has completado el ejercicio práctico de instrucciones personalizadas, habrás visto `.github/copilot-instructions.md` en acción; si no, este es un buen momento para echarle un vistazo rápido. Antes de asignar trabajo al agente en la nube de Copilot, revisa los archivos de instrucciones incluidos en este repositorio, sin modificarlos, para reconocer después sus efectos.

Abre los siguientes archivos en la interfaz web de GitHub de tu repositorio o en un codespace si ya tienes uno en ejecución:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las expectativas sobre convenciones de TypeScript y comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que delimita estas instrucciones a archivos `**/*.test.ts`.

Cuando asignes la incidencia `Code lacks documentation` al agente en la nube en la siguiente sección, observa la solicitud de incorporación de cambios resultante para comprobar los comentarios TSDoc, las convenciones de TypeScript y las cabeceras de comentario. Estos elementos proceden de estos archivos de instrucciones. Volveremos a mencionarlo al revisar las solicitudes de incorporación de cambios en un ejercicio posterior.

## Configuración del entorno de desarrollo para el agente en la nube de Copilot

Crear código, independientemente de quién participe, suele requerir un entorno específico y ejecutar algunos scripts de configuración para garantizar que todo esté preparado. Lo mismo ocurre al asignar tareas a Copilot, que las realiza de forma similar a un ingeniero de software.

El agente en la nube utiliza [GitHub Actions][github-actions] para su entorno de trabajo. Puedes personalizar este entorno creando un [flujo de configuración especial][setup-workflow], definido en el archivo `.github/workflows/copilot-setup-steps.yml`, que se ejecutará antes de que empiece a trabajar. Esto permite que tenga acceso a las herramientas de desarrollo y a las dependencias necesarias. Esta configuración ya está preparada para el laboratorio y facilita el aprendizaje. Garantiza que Copilot tenga acceso a Node.js, las dependencias del proyecto, los binarios del navegador para las pruebas de extremo a extremo y la base de datos SQLite migrada y poblada para la aplicación Astro única:

```yaml
name: "Copilot Setup Steps"

# Permite ejecutar el flujo de trabajo desde la pestaña Actions del repositorio
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Establece los permisos mínimos necesarios para tus pasos. Copilot recibirá su propio token para las operaciones.
    permissions:
      # Para clonar el repositorio, por ejemplo, necesitarás permiso contents: read. Si no lo clonas, Copilot lo hará automáticamente después de completar estos pasos.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuración de frontend: Node.js, Astro y Drizzle/libSQL
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y carga la base de datos SQLite local para que las compilaciones y las pruebas tengan datos.
      - name: Set up the database
        run: npm run db:setup
```

El archivo parece cualquier otro flujo de trabajo de GitHub, pero tiene algunos aspectos clave:

- Contiene un único trabajo llamado `copilot-setup-steps`. Este trabajo se ejecuta en GitHub Actions antes de que Copilot empiece a trabajar en la solicitud de incorporación de cambios.
- Observa el desencadenador `workflow_dispatch`, que permite ejecutar el flujo de trabajo manualmente desde la pestaña **Actions** de tu repositorio. Esto resulta útil para comprobar que el flujo se ejecuta correctamente en lugar de esperar a que lo haga Copilot.

## Añadir documentación

Aunque todos conocen la importancia de la documentación, la mayoría de los proyectos tiene información desactualizada o carece de ella por completo. Este tipo de deuda técnica suele quedar sin abordar, lo que reduce la productividad y dificulta mantener el código o incorporar a nuevos desarrolladores al equipo. Afortunadamente, Copilot destaca en la creación de documentación y esta es una incidencia perfecta para asignarla al agente en la nube. Trabajará en segundo plano para generar la documentación necesaria. En un ejercicio posterior volverás para revisar su trabajo.

1. Navega a tu repositorio en github.com en una pestaña nueva del navegador.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el cuadro de diálogo de creación de incidencias.
4. Selecciona **Blank issue** para crear la incidencia.
5. Establece el **Title** como `Code lacks documentation`.
6. Establece el **Description** con:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. Selecciona **Create** para crear la incidencia.
8. En la parte derecha, selecciona **Assign to Copilot** para abrir el cuadro de asignación.

  ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

  ![Detalles de asignación de Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecciona la pestaña **Pull Requests**.
11. Abre la solicitud de incorporación de cambios recién creada, que tendrá un título parecido a `[WIP]: Code lacks documentation`. Si no aparece una solicitud nueva en la lista, espera uno o dos minutos y actualiza la ventana del navegador.
12. Después de unos minutos, Copilot debería haber creado una lista de tareas.

> [!NOTE]
> Puede tardar varios minutos en aparecer la lista de tareas de Copilot en la solicitud de incorporación de cambios. Copilot está creando su entorno (ejecutando el flujo destacado anteriormente), analizando el proyecto y determinando el mejor enfoque para resolver el problema.

13. Revisa la lista y las tareas que va a completar.
14. Desplázate por la cronología de la solicitud de incorporación de cambios y deberías ver una actualización que indique que Copilot ha comenzado a trabajar en la incidencia.
15. Selecciona el botón **View session**.

  ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Puede que tengas que actualizar la ventana para ver el indicador actualizado.

16. Observa que puedes desplazarte por la sesión en directo y ver cómo Copilot resuelve el problema: explora el código y comprende su estado, se detiene a reflexionar y decidir el plan adecuado y, por último, crea código.

Este proceso puede tardar varios minutos. Uno de los objetivos principales del agente en la nube de Copilot es permitirle realizar tareas de forma asincrónica y liberar tiempo para centrarnos en otras tareas. Vamos a aprovechar esa función asignando otra tarea al agente en la nube y dedicando nuestra atención a escribir código para añadir funciones a la aplicación.

## Añadir una sección de juegos relacionados a la página de detalles

Como hemos visto, una de las grandes ventajas del agente en la nube de GitHub Copilot es la posibilidad de repartir el trabajo: puedes concentrarte en un conjunto de tareas mientras él se ocupa de otro. Aunque añadir una sección de juegos relacionados para el equipo de diseño no tendría que llevar mucho tiempo, ese tiempo podría dedicarse a otras tareas. ¡Asignémosla al agente en la nube!

1. Vuelve a tu repositorio en github.com.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue**.
4. Selecciona **Blank issue** para utilizar la plantilla en blanco.
5. Establece el **Title** como `Show related games on the game details page`.
6. Establece el **Description** con:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. Selecciona **Create** para crear la incidencia.
8. En la parte derecha, selecciona **Assign to Copilot** para abrir el cuadro de asignación.
9. Selecciona **Assign**.

Poco después, deberías ver unos ojos 👀 en el primer comentario de la incidencia, lo que indica que Copilot está trabajando.

![Copilot utiliza el emoji de ojos para indicar que está trabajando en la incidencia](../../../_images/ex4-issue-eyes-emoji.png)

¡Copilot está trabajando diligentemente en tu segunda solicitud! El agente en la nube funciona de forma similar a un ingeniero de software, así que no tienes que supervisarlo activamente: puedes revisarlo una vez que haya terminado. Centremos nuestra atención en crear y utilizar agentes personalizados.

## Resumen y próximos pasos

Esta lección ha explorado [el agente en la nube de Copilot][copilot-agents]. Con el agente en la nube puedes asignar incidencias a Copilot para que las resuelva de forma asincrónica. Puedes utilizar Copilot para resolver deuda técnica, crear funciones nuevas o migrar código de un framework a otro.

Has explorado estos conceptos:

- personalizar el entorno para generar código;
- garantizar que las operaciones se realicen de forma segura;
- comprender la importancia de definir correctamente el alcance de las incidencias;
- asignar incidencias a Copilot.

Mientras el agente en la nube trabaja diligentemente en segundo plano, podemos centrarnos en crear y utilizar agentes personalizados. [El agente en la nube de Copilot también puede utilizar servidores MCP][cloud-agent-mcp] y dispone de instrucciones personalizadas, que hemos explorado en los módulos anteriores.

## Recursos

- [Acerca del agente en la nube de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas del flujo de configuración del agente en la nube de Copilot][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
