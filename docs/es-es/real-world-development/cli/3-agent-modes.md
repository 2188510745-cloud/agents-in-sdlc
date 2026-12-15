---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Usa Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia y el modo Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Comenzamos añadiendo una función pequeña al proyecto. Sin embargo, los cambios mayores requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está diseñado para trabajar con el flujo de una organización y garantizar que creemos las cosas adecuadas de la manera adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso de desarrollo típico dirigido por agentes: comenzarás a partir de una incidencia para generar una función nueva, comprobarás que el código es válido, que la función se comporta como se espera y que finalmente se combina correctamente en el proyecto.

> [!NOTE]
> Utilizarás la misma conversación y rama a medida que avances por el flujo de trabajo de la función. Normalmente tendrías ramas o solicitudes de incorporación de cambios distintas para los diferentes tipos de archivos, pero aquí tomaremos un atajo para centrarnos en los conceptos principales.

Al comenzar, en esta lección:

- iniciarás una conversación nueva con Copilot desde una incidencia de GitHub;
- definirás los requisitos en el modo Plan;
- implementarás la función con el modo Autopilot;
- revisarás el código;
- validarás la función manualmente en un navegador reenviado.

A medida que continúes con la función, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás validación con MCP, crearás un agente de QA y abrirás la solicitud de incorporación de cambios de la función.

## Escenario

El catálogo de Tailspin Toys crece y los visitantes necesitan reducir los juegos por categoría y editor. La incidencia del backlog describe la función, pero detalles como combinar categorías requieren una decisión previa a la programación. Utilizarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación limitada con Autopilot.

## Contexto

La incorporación de agentes de programación con IA al flujo de desarrollo no cambia los fundamentos. Si acaso, los hace todavía más importantes. La mayoría de los desarrolladores sigue un flujo parecido a este:

1. Partir de una incidencia registrada que describa el trabajo.
2. Crear un plan de lo que hay que desarrollar.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios.
7. Cuando el código haya sido revisado y el proceso de integración continua haya tenido éxito, combinarlo.

> [!NOTE]
> Los detalles exactos variarán según el equipo y la organización, pero la mayoría seguirá una variación del proceso anterior.

Si te ciñes a este enfoque estándar, te aseguras de que el código generado por IA cumpla los requisitos establecidos y pase el mismo proceso de revisión que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla la autonomía del agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre modos:

- **Interactive**: tú y el agente trabajáis juntos. El agente propone cambios y espera tus indicaciones antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma: escribe código, ejecuta pruebas y repite el proceso hasta completar la tarea.

Empieza en el modo Plan, revisa el plan y utiliza Autopilot para implementarlo.

## Comenzar desde la incidencia

Antes de iniciar el trabajo de filtrado, vuelve a tu codespace y comprueba que el repositorio y el terminal estén preparados.

1. Vuelve a tu codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que se ha combinado la solicitud de incorporación de cambios de las valoraciones por estrellas.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Utiliza las teclas de dirección para destacar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia a la indicación y volver a la pestaña **Session**.

Observa que la indicación comienza con `#7` o un número parecido. El símbolo `#` permite incorporar al contexto una incidencia o solicitud de incorporación de cambios de GitHub.

## Planificar la función de filtrado

La planificación te permite definir el enfoque de implementación de una función o tarea antes de entregarla a Copilot. Para cualquier tarea compleja, siempre es recomendable dedicar tiempo a planificar. Cambia al modo Plan y pide a Copilot que cree el plan.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Confirma que el indicador situado bajo la indicación muestra **Plan**.
2. Después de la referencia a la incidencia añadida en el paso anterior, introduce la indicación siguiente:

   ```plaintext
   Create a plan for implementing this feature.
   ```

¡Copilot se pondrá a trabajar en el plan! Comenzará explorando el proyecto y determinando el mejor enfoque.

3. Durante el proceso, Copilot puede hacer preguntas sobre el funcionamiento de los filtros. Respóndelas según tus preferencias. ¡No hay respuestas incorrectas!
4. Cuando el plan esté completo, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandirlo.
5. Desplázate hacia arriba y hacia abajo para revisar el plan.
6. Pide a Copilot que revise cualquier parte del plan que no coincida con tus decisiones.

## Aprobar Autopilot

Con el plan escrito y revisado, ¡es el momento de implementarlo! Dejemos que Copilot haga su trabajo con Autopilot.

Autopilot permitirá a Copilot iterar sobre el problema hasta considerar que está resuelto.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción con una etiqueta similar en la versión que tengas instalada.
2. Confirma que el indicador situado bajo la indicación muestra **Autopilot**.
3. Observa cómo Copilot recorre el plan establecido, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si Copilot informa de dependencias ausentes o un conflicto de puerto, resuelve el problema de configuración antes de considerar completas las comprobaciones.

## Revisar y verificar la implementación

Cuando se genera el código, debe revisarse antes de combinarse, igual que cualquier otro código. Revisaremos el código y ejecutaremos el sitio para comprobar que todo es correcto.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactive. Confirma que el indicador ya no muestra **Plan** ni **Autopilot**.
2. Introduce `/diff` e inspecciona la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Cuando hayas revisado el código, pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que resuelva los errores.

## Explorar la nueva funcionalidad

Vale, el código parece correcto, pero ¿funciona? Vamos a iniciar la aplicación como antes y abrir el sitio mediante el puerto reenviado de Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, el filtrado por editor y las combinaciones acordadas en el plan.
4. Confirma que el restablecimiento y el comportamiento sin resultados coinciden con la incidencia y tus decisiones.
5. Vuelve a tu codespace y pide a Copilot que detenga el servidor de desarrollo iniciado.

## Resumen y próximos pasos

Has utilizado distintos modos de conversación para crear y revisar una función. En esta lección:

- iniciaste una conversación nueva con Copilot desde una incidencia de GitHub;
- definiste los requisitos en el modo Plan;
- implementaste la función con el modo Autopilot;
- revisaste el código;
- validaste la función manualmente en un navegador reenviado.

A continuación, profundizaremos un poco más en cómo se genera el código para garantizar que siga las prácticas documentadas mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
