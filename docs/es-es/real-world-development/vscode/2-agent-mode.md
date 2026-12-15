---
title: "Ejercicio 2 - Añadir nuevas funciones con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso las actualizaciones más sencillas de una aplicación suelen requerir cambios en varios archivos y operaciones como ejecutar pruebas. Como desarrollador, el flujo habitual consiste en localizar todos los archivos necesarios, realizar los cambios, ejecutar las pruebas, depurar, averiguar qué archivo se ha olvidado, hacer otra actualización… La lista continúa.

Aquí es donde entra en juego el modo agente de Copilot.

El modo agente de Copilot está diseñado para actuar con mayor autonomía en el IDE. Se comporta de forma similar a un desarrollador: comienza explorando la estructura del proyecto, realiza las actualizaciones necesarias, ejecuta tareas como las pruebas y corrige automáticamente los errores detectados. Vamos a explorar cómo utilizar el modo agente para introducir una funcionalidad nueva en el sitio.

> [!NOTE]
> Aunque los nombres sean similares, el modo agente y el agente en la nube están diseñados para experiencias distintas. El modo agente realiza las tareas en el IDE y permite ciclos rápidos de revisión e interacción. El agente en la nube está pensado como compañero de programación: trabaja de forma asincrónica, como un miembro del equipo, e interactúa mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo:

- el modo agente de Copilot puede explorar el proyecto, identificar los archivos relevantes y realizar cambios coordinados;
- el modo agente de GitHub Copilot puede implementar funciones nuevas en la interfaz y la capa de datos;
- revisar los cambios y las pruebas generados por el modo agente antes de combinarlos en el código.

## Escenario

A medida que crece la lista de juegos, quieres permitir a los usuarios filtrar por categoría y editorial. Ya añadiste un ayudante de editoriales en el ejercicio anterior y ahora completarás el resto del trabajo de capa de datos, interfaz y pruebas con el modo agente de Copilot.

## Ejecutar el sitio de Tailspin Toys

Antes de realizar cambios, vamos a explorar el sitio de Tailspin Toys para comprender su funcionamiento actual.

El sitio es una plataforma de crowdfunding de juegos de mesa con temática de desarrollo. Permite listar juegos y mostrar detalles sobre ellos. Se trata de una única aplicación Astro que convierte las páginas en HTML estático durante la compilación. Las páginas consultan directamente una base de datos SQLite local desde su frontmatter mediante Drizzle ORM; no existe una API de backend independiente ni un framework de interfaz del lado del cliente. Los ayudantes reutilizables de acceso a datos viven en `src/lib/`, y la interactividad se añade con un pequeño `<script>` de Astro aislado mediante las API estándar del DOM.

### Iniciar el sitio

Para facilitar la ejecución del sitio, se proporciona una tarea `npm run dev` que inicia el único servidor de desarrollo de Astro:

1. Vuelve a tu codespace. Deberías haber vuelto a `main` después del ejercicio anterior.
2. Abre una ventana de terminal nueva dentro de tu codespace pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y cambia a una rama nueva para este trabajo de filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Ejecuta el comando siguiente para iniciar el sitio:

   ```bash
   npm run dev
   ```

   Cuando el servidor de desarrollo de Astro esté listo, verás un banner con la URL, parecido al siguiente:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un cuadro de diálogo para abrir una ventana del navegador en `http://localhost:4321`, ciérralo seleccionando la **x**.

5. Abre el sitio manteniendo pulsadas <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la dirección del servidor Astro `http://localhost:4321` en el terminal.

> [!NOTE]
> En un codespace, al seleccionar el enlace de la URL local desde el terminal del codespace se redirigirá automáticamente a `https://<nombre-de-tu-codespace>-4321.app.github.dev/`. Este es un túnel privado a tu codespace, que aloja el servidor web.

### Explorar el sitio

Cuando el sitio esté en ejecución, podrás explorar su funcionamiento. Sus funciones principales incluyen:

- **Página de inicio**: muestra una lista de juegos de mesa con sus títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, se abre una página con más información, como título, descripción, editorial y categoría.

## Explorar el backlog con Copilot

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de comenzar los ejercicios siguientes, vuelve a tu codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. La selección del modo y del modelo varía según el ejercicio; cada paso lo indica cuando resulta relevante.

La implementación inicial del sitio funciona, pero queremos ampliarla con nuevas funciones. Empecemos revisando el backlog. Cuando creaste el proyecto a partir de la plantilla, se creó automáticamente un backlog de incidencias: pide a GitHub Copilot que te muestre esos elementos.

1. Selecciona **Agent** en el selector de agentes de la vista de Chat. El agente **Agent** planifica e implementa cambios de forma autónoma en varios archivos, ejecuta comandos de terminal e invoca herramientas.

   ![Captura de pantalla que muestra el selector de agentes de la vista de Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** entre los modelos disponibles.

> [!CAUTION]
> Los autores de este taller no expresan preferencia por un modelo concreto. Para crear el taller utilizamos Claude Sonnet 4.5 y por eso lo incluimos en las instrucciones. Esperamos que las sugerencias de código sean relativamente uniformes y proporcionen una buena experiencia. Sin embargo, como los modelos LLM no son deterministas, es posible que las sugerencias recibidas difieran de las mostradas en el taller. Esto es normal y esperable.

> [!NOTE]
> Debido al carácter probabilístico de los modelos LLM, Copilot puede utilizar un comando MCP distinto y aun así completar la tarea.

3. Pregunta a Copilot por el backlog de incidencias enviando la indicación siguiente:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para ejecutar el comando que lista todas las incidencias.
5. Revisa la lista generada.

Observa que Copilot también ha priorizado los elementos según los que considera más útiles para el usuario.

## Revisar los archivos de instrucciones

Antes de iniciar al agente para generar el código, conviene revisar el archivo de instrucciones que utilizarás para proporcionar a Copilot el contexto de su trabajo. Aprovecharás el archivo de [interfaz de usuario (UI)][ui-instructions], que contiene contexto sobre cómo añadir funcionalidades al sitio.

1. En tu codespace, navega a `.github/instructions/ui.instructions.md`.
2. Observa la orientación general sobre cómo abordar la incorporación de funciones. Incluye:
   - una visión general de la arquitectura;
   - principios de diseño de componentes, comprobabilidad y accesibilidad;
   - enlaces a archivos de instrucciones específicos para distintos tipos de archivo, como Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones permiten hacer referencia a otros archivos de instrucciones y a archivos del proyecto. Las rutas son relativas a la ubicación del archivo de instrucciones. Esto permite reutilizarlos, dividir instrucciones complejas en partes manejables y proporcionar ejemplos y plantillas.

## Implementar la funcionalidad de filtrado

Para completar el filtrado harán falta al menos tres cambios en la aplicación:

- añadir o perfeccionar la lógica de filtrado restante en la capa de datos (`src/lib/`);
- añadir o actualizar las pruebas del comportamiento de filtrado;
- actualizar la página de listado de juegos para incorporar la interfaz de filtrado.

Además, las pruebas deben ejecutarse y pasar antes de combinar los cambios en el código. ¡El modo agente de Copilot puede realizar estas tareas!

1. Puedes continuar en la conversación actual con Copilot o iniciar una nueva seleccionando **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui** como archivo de instrucciones.

   ![Captura de pantalla con un ejemplo de selección del archivo de instrucciones de interfaz de usuario](../../../_images/ex3-select-instructions-file.png)

3. Confirma que **Agent** sigue seleccionado en el selector de agentes de la vista de Chat.
4. Confirma que **Claude Sonnet 4.5** sigue seleccionado como modelo.
5. Pide a Copilot que implemente la función a partir de la incidencia relacionada del backlog con la indicación siguiente:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot comienza explorando el proyecto y localizando los archivos asociados a la función. Debería encontrar tanto los ayudantes de la capa de datos como la interfaz y las pruebas. Después comenzará a modificar los archivos y ejecutar las pruebas.

   ![Captura de pantalla que muestra a Copilot explorando los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot realizará varias tareas, como explorar el proyecto, modificar archivos y ejecutar pruebas. Puede tardar unos minutos según la complejidad de la tarea y el código. Durante ese proceso pueden aparecer los botones **Keep** y **Undo** en el editor. Cuando Copilot termine, tendrás una opción **Keep** o **Undo** para todos los cambios; no hace falta seleccionarlas mientras el trabajo está en curso.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.
8. Puede haber pausas o que alguna prueba falle durante el proceso. ¡Es normal! Copilot alternará entre generación de código y pruebas hasta completar la tarea y no detectar errores.
9. Explora el código generado en busca de posibles problemas.

> [!CAUTION]
> Recuerda que siempre es importante revisar el código generado por Copilot o cualquier otra herramienta de inteligencia artificial.

10. Vuelve al navegador con el sitio en ejecución y explora la nueva funcionalidad.
11. Cuando hayas confirmado que todo funciona y hayas revisado el código, selecciona **Keep** en la ventana de Copilot Chat.
