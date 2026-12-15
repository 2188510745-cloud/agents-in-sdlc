---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es fundamental al trabajar con inteligencia artificial generativa. Si una tarea debe realizarse de una manera concreta o hay información de contexto que Copilot debería conocer, debes asegurarte de que ese contexto esté disponible. Hay varias formas de compartir contexto específico con Copilot. Una de las principales son los [archivos de instrucciones][instruction-files], que sirven para proporcionar indicaciones sobre la generación de código.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto específico del proyecto, las directrices de programación y los estándares de documentación mediante instrucciones personalizadas del repositorio y archivos de instrucciones con alcance por ruta;
- generarás la primera parte de datos para el filtrado, un ayudante de editoriales, con las instrucciones actuales;
- añadirás un nuevo estándar global a `.github/copilot-instructions.md`;
- volverás a ejecutar la misma indicación y comprobarás cómo el código generado adopta el nuevo estándar;
- confirmarás la actualización de instrucciones y la parte de filtrado en `main` para que Copilot pueda utilizar las nuevas directrices en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede diferir de algunos estándares definidos. Copilot no es determinista. El objetivo de este ejercicio es observar la tendencia de cambio después de actualizar las instrucciones, no obtener una salida idéntica carácter por carácter.

## Archivos de instrucciones

### Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene directrices y requisitos para sus prácticas de desarrollo. Estos incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe utilizar el modo oscuro y tener un aspecto moderno.
- Debe añadirse documentación al código mediante comentarios TSDoc.
- Debe añadirse un bloque de comentarios al principio de cada archivo que describa su función.

Mediante los archivos de instrucciones te asegurarás de que Copilot tenga la información correcta para realizar las tareas conforme a las prácticas destacadas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar a Copilot contexto y preferencias para que pueda comprender mejor tu estilo de programación y tus requisitos. Esta función puede ayudarte a orientar a Copilot y obtener sugerencias y fragmentos de código más relevantes. Puedes especificar tus convenciones de programación, bibliotecas e incluso los tipos de comentarios que prefieres incluir en el código. Puedes crear instrucciones para todo el repositorio o para tipos de archivo específicos según la tarea.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones que se envía a Copilot en **todas** las solicitudes del repositorio. Debe contener información del proyecto —contexto relevante para la mayoría de las solicitudes de chat o CLI—, como la pila tecnológica, una visión general de lo que se está creando, las prácticas recomendadas y otras indicaciones globales.
- Los archivos `.github/instructions/*.instructions.md` se pueden crear para tareas o tipos de archivo concretos. Puedes utilizarlos para proporcionar directrices para lenguajes como TypeScript o Astro, o para tareas como crear un componente de interfaz o un nuevo conjunto de pruebas unitarias.

> [!NOTE]
> Cuando trabajas en el IDE, los archivos de instrucciones solo se utilizan para generar código en Copilot Chat, no para autocompletar código ni para sugerencias de edición.
>
> Copilot Chat, Copilot CLI y el agente en la nube de Copilot utilizan los archivos de instrucciones del repositorio y los archivos `*.instructions.md` (con frontmatter `applyTo`) al generar código.
>
> Por último, Copilot [admite archivos de instrucciones que siguen otros estándares][custom-instructions-support], como AGENTS.md y CLAUDE.md.

### Prácticas recomendadas para gestionar archivos de instrucciones

Una explicación completa sobre cómo crear archivos de instrucciones queda fuera del alcance de este taller. Los ejemplos del proyecto de muestra muestran un enfoque representativo:

- Mantén las instrucciones de `copilot-instructions.md` centradas en la orientación del proyecto, como una descripción de lo que se está creando, la estructura del proyecto y los estándares globales de programación.
- Usa archivos `*.instructions.md` para proporcionar instrucciones específicas para tipos de archivo (pruebas unitarias, componentes de Astro, capa de datos) o tareas concretas.
- Utiliza lenguaje natural. Mantén las indicaciones claras y proporciona ejemplos de cómo debería o no debería verse el código.

No existe una única forma correcta de crear archivos de instrucciones, igual que no existe una única forma correcta de utilizar la inteligencia artificial. Mediante la experimentación descubrirás cuál funciona mejor para tu proyecto.

> [!TIP]
> Todo proyecto que utilice GitHub Copilot debería contar con una colección sólida de archivos de instrucciones. Al explorar los de este proyecto, encontrarás archivos para numerosos tipos de tareas, como [actualizaciones de interfaz de usuario][ui-instructions] y [Astro][astro-instructions].
>
> Copilot también puede ayudar a generar archivos de instrucciones. Cada superficie funciona de una manera distinta (por ejemplo, **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI); la lección correspondiente indicará dónde usarla.
>
> ¿Buscas plantillas o un punto de partida? Explora [awesome-copilot][awesome-copilot], un repositorio con archivos de instrucciones, agentes personalizados y otros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explora los archivos de instrucciones personalizadas de este proyecto

Dedica unos minutos a leer los archivos de instrucciones incluidos en este repositorio: hay un archivo principal `copilot-instructions.md` y una colección de archivos `*.instructions.md` para distintas tareas. Ábrelos en el editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo y observa la breve descripción del proyecto, además de secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. En **Code standards**, observa la guía anidada sobre **GitHub Actions Workflows**.
3. Abre la carpeta `.github/instructions` y revísala. Verás instrucciones para archivos de Astro, la capa de datos de Drizzle, pruebas y mucho más.
4. Abre `.github/instructions/unit-tests.instructions.md`. Fíjate en el campo `applyTo` al principio: establece un patrón global relativo a la raíz del repositorio que determina a qué archivos se aplican las instrucciones. Aquí, cualquier archivo de pruebas de TypeScript, por ejemplo uno que siga el patrón `**/*.test.ts`, coincidirá.
5. Observa las instrucciones específicas para crear pruebas unitarias de este proyecto.
6. Por último, abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Observa los enlaces a otros archivos de instrucciones y a archivos existentes del proyecto. Esto permite dividir conjuntos de instrucciones grandes en archivos reutilizables y más pequeños y dirigir a Copilot hacia ejemplos que puede seguir.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de programación del proyecto, pero todavía no exige documentación dentro del código. En los pasos siguientes, añadirás reglas para comentarios TSDoc y cabeceras de comentario a nivel de archivo.

## Crear una rama para los cambios

Vamos a seguir algunas prácticas recomendadas y crear una rama para los cambios.

1. Vuelve a tu codespace desde el ejercicio anterior.
2. Abre un terminal nuevo pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y cambia a una rama nueva:

   ```bash
   git checkout -b custom-instructions
   ```

## Utilizar Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de comenzar los ejercicios siguientes, vuelve a tu codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. La selección del modo y del modelo varía según el ejercicio; cada paso lo indica cuando resulta relevante.

Para ver el efecto de las instrucciones personalizadas, comienza enviando una indicación con el archivo de instrucciones actual. Después lo actualizarás y volverás a enviar la misma indicación para observar la diferencia.

1. Cierra las pestañas abiertas del editor de ejercicios anteriores para que Copilot solo tenga el contexto deseado.
2. Abre `src/lib/publishers.ts` para que Copilot sepa dónde debe quedar el ayudante.
3. Selecciona **Agent** en el selector de agentes de la vista de Chat.

   ![Captura de pantalla que muestra el selector de agentes de la vista de Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía la indicación siguiente:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explora el proyecto y aplica las actualizaciones de código, que suelen abarcar el archivo del ayudante y sus pruebas.
6. Observa que el ayudante propuesto es una función tipada que toma un cliente `db` como primer argumento y devuelve una matriz tipada de editoriales. Esto procede de las convenciones de la capa de datos de `.github/instructions/drizzle.instructions.md`, que se aplica a `src/lib/*.ts`.
7. Observa que el código propuesto no incluye comentarios TSDoc ni una cabecera de comentario a nivel de archivo.

> [!CAUTION]
> Como Copilot no es determinista, existe la posibilidad de que añada comentarios de documentación incluso sin indicárselo. Si ocurre, no pasa nada: el objetivo sigue siendo la mejora de consistencia después de actualizar las instrucciones.

## Añadir un nuevo estándar al repositorio

Como hemos indicado, `.github/copilot-instructions.md` está diseñado para proporcionar información del proyecto a Copilot. Vamos a documentar los estándares de programación del repositorio para mejorar las sugerencias de código.

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, cerca de la línea 27. Observa que documenta los estándares de programación del proyecto, pero todavía no incluye una regla sobre documentación dentro del código.
3. Añade las líneas siguientes justo debajo de los estándares existentes para indicar a Copilot que añada cabeceras de archivo y comentarios TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Como viste en la lección anterior, los archivos de instrucciones pueden crearse en el repositorio (`.github/copilot-instructions.md`) para indicaciones globales o como archivos `*.instructions.md` para lenguajes, tipos de archivo o tareas concretas. El archivo del repositorio es el lugar adecuado para estándares globales como la regla de comentarios de documentación que acabas de añadir.

## Volver a ejecutar la indicación y observar el cambio

1. Vuelve a Copilot Chat y selecciona **New Chat** para limpiar el contexto.
2. Vuelve a `src/lib/publishers.ts` para que Copilot se centre en el archivo correcto.
3. Envía la **misma indicación** que antes:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observa que el archivo propuesto comienza ahora con un bloque de comentarios parecido a:

   ```typescript
   /**
    * Ayudantes de acceso a datos de editoriales para la plataforma de crowdfunding Tailspin Toys.
    * Proporciona funciones para obtener información de editoriales desde la base de datos.
    */
   ```

5. Observa que la función propuesta ahora incluye un comentario TSDoc parecido a:

   ```typescript
   /**
    * Devuelve una lista de todas las editoriales con su identificador y nombre.
    *
    * @param db - El cliente de base de datos Drizzle.
    * @returns Una promesa que resuelve con una matriz de objetos de editorial.
    */
   ```

Acabas de orientar a Copilot para que siga un nuevo estándar del proyecto y lo aplique a código real que se utilizará en el siguiente ejercicio.

## Confirmar las instrucciones y enviar la rama

Los archivos de instrucciones son activos del repositorio y se gestionan con el mismo enfoque de control de versiones que cualquier otro elemento. Vamos a confirmar y enviar la rama a nuestro repositorio.

1. Abre una ventana de terminal nueva pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Desde el terminal, confirma que están presentes la actualización de instrucciones y los cambios del ayudante ejecutando:

   ```bash
   git status
   ```

3. Desde el terminal, prepara y confirma la actualización de instrucciones y todos los archivos que Copilot haya cambiado para crear la base del ayudante:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Si git status muestra actualizaciones adicionales compatibles, por ejemplo pruebas, añade esos archivos también.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Desde el terminal, envía la rama al repositorio:

   ```bash
   git push -u origin custom-instructions
   ```

## Crear y combinar una solicitud de incorporación de cambios

Con la rama enviada, podemos crear una solicitud de incorporación de cambios y vincularla a la incidencia sobre estándares de documentación del backlog. Podríamos hacerlo manualmente, pero Copilot puede hacerlo por nosotros mediante las herramientas de GitHub ya conectadas al proyecto.

> [!NOTE]
> Este es el primer ejercicio en el que Copilot actuará en GitHub por ti. La plantilla del proyecto ya integra las herramientas de GitHub en el entorno, así que no hay que configurar nada. La primera vez que Copilot utilice una de ellas, es posible que VS Code solicite iniciar sesión en GitHub. Sigue las indicaciones para permitirlo. Aprenderás cómo funciona esta conexión (Model Context Protocol) en un ejercicio posterior.

1. Abre Copilot Chat dentro de tu codespace.
2. Pulsa <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir Copilot Chat y asegúrate de que **Agent** esté seleccionado en el selector de agentes.
3. Pide a Copilot que encuentre la incidencia relacionada con actualizar los archivos de instrucciones y cree una solicitud de incorporación de cambios desde la rama actual que describa tanto las actualizaciones de instrucciones como la nueva base del ayudante de editoriales:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot comenzará a buscar la incidencia y crear la solicitud.
5. Cuando se solicite **Allow** para que Copilot realice acciones de GitHub en tu nombre, revisa el comando y selecciona **Allow** si procede.
6. Cuando se haya creado la solicitud, pide a Copilot que la combine y vuelva con tu rama a main con la indicación siguiente:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Cuando se solicite **Allow** para que Copilot realice acciones de GitHub y ejecute comandos de shell, revisa la acción y selecciona **Allow** si procede.

¡Ya has creado y combinado una solicitud de incorporación de cambios con ayuda de GitHub Copilot!

## Resumen y próximos pasos

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones de este proyecto y utilizaste Copilot Chat en VS Code para:

- enviar una indicación de generación de código y observar qué produce Copilot con las instrucciones existentes;
- añadir un nuevo estándar global a `.github/copilot-instructions.md`;
- volver a ejecutar la misma indicación y observar cómo el código propuesto adopta el nuevo estándar;
- confirmar la actualización de instrucciones y la base del ayudante en `main` para que el siguiente ejercicio pueda aprovecharlas.

A continuación, pondrás esas instrucciones en práctica en el [modo agente][next-lesson] mientras Copilot añade una función nueva en todo el código.

## Recursos

- [Archivos de instrucciones para la personalización de GitHub Copilot][instruction-files]
- [Prácticas recomendadas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas para Copilot][copilot-instructions-five-tips]
- [Instrucciones personalizadas personales para GitHub Copilot][personal-instructions]
- [Awesome Copilot: colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
