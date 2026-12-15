---
title: "Lección 6 - Validar la funcionalidad con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y utilízalo para explorar la función de filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como ya hemos señalado, escribir código no es la única parte del trabajo. También necesitamos trabajar con datos, servicios externos y automatizaciones que estén disponibles para Copilot. Aquí es donde entran en juego los servidores MCP. Los servidores MCP permiten a Copilot ir más allá de las funciones integradas en la CLI y proporcionarle herramientas y servicios adicionales.

En esta lección:

- comprenderás qué es Model Context Protocol (MCP) y cómo lo utiliza Copilot CLI;
- añadirás el servidor MCP de Playwright si aún no está disponible;
- pedirás al agente que controle un navegador y explore la función de filtrado.

## Escenario

Las pruebas unitarias y de extremo a extremo son importantes, pero validar las actualizaciones de la interfaz requiere interactuar con ella. Quieres permitir que Copilot utilice el sitio web como lo haría un usuario y automatice todavía más cómo se realizan los cambios, con el fin de tener mayor confianza en que las actualizaciones funcionan como se espera.

## Qué es Model Context Protocol (MCP)

[Model Context Protocol (MCP)][mcp-blog-post] proporciona a los agentes de IA una forma de comunicarse con herramientas y servicios externos. Mediante MCP, los agentes pueden comunicarse con herramientas y servicios externos en tiempo real. Esto les permite acceder a información actualizada y realizar acciones en tu nombre.

Estas herramientas y recursos se acceden a través de un servidor MCP, que actúa como puente entre el agente de IA y las herramientas y servicios externos. Cada servidor MCP representa un conjunto distinto de herramientas y recursos a los que puede acceder el agente de IA.

Dos servidores MCP populares son:

- **[Servidor MCP de GitHub][github-mcp]**: proporciona acceso a API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios de GitHub.
- **[Servidor MCP de Playwright][playwright-mcp-server]**: proporciona funciones de automatización del navegador mediante Playwright.

Hay muchos servidores MCP disponibles. GitHub aloja un [registro de MCP][mcp-registry] para mejorar su descubrimiento y las aportaciones al ecosistema.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia del proyecto. Antes de utilizarlos, revisa su código fuente, verifica el editor y considera sus implicaciones de seguridad.

## Añadir el servidor MCP de Playwright

Si el servidor MCP de Playwright todavía no está disponible, añádelo para que Copilot pueda interactuar con el sitio web como lo haría un usuario.

> [!NOTE]
> Si Playwright MCP ya está configurado en Copilot CLI, omite estos pasos de configuración y continúa con la siguiente sección.

1. Vuelve a tu codespace.
2. Abre el cuadro de diálogo para añadir un servidor MCP introduciendo el siguiente comando en Copilot CLI:

   ```plaintext
   /mcp add
   ```

3. En name, introduce `playwright` y pulsa <kbd>Tab</kbd>.
4. Confirma el tipo de servidor **STDIO** pulsando <kbd>Enter</kbd> y, después, <kbd>Tab</kbd>.
5. Pega el texto siguiente en el cuadro de diálogo **Command**:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pulsa <kbd>Control</kbd>+<kbd>S</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para guardar el nuevo servidor MCP.
7. Pulsa <kbd>Esc</kbd> para salir del cuadro de diálogo de MCP.

## Pedir a Copilot que explore la función mediante Playwright

Antes comprobaste manualmente que la función se comportaba como se esperaba. ¡Ahora vamos a utilizar el servidor MCP de Playwright disponible en Copilot para hacer lo mismo!

1. Utiliza la indicación siguiente para decir a Copilot que use el servidor MCP de Playwright y valide la funcionalidad:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> No es necesario indicar a Copilot que utilice el servidor MCP, ya que normalmente lo descubrirá por sí mismo. Pero como ya sabes qué herramienta debería usar, no está de más orientarlo en la dirección correcta. Esto ayuda a obtener resultados más uniformes y a ahorrar algunos tokens.

2. Observa cómo Copilot enumera los distintos pasos que realiza en el navegador para confirmar el funcionamiento de la función.
3. Lee el informe y comprueba que todo se comporta como se espera.

Copilot iniciará el servidor, utilizará Playwright para interactuar con el sitio web, detendrá el servidor y te proporcionará un informe.

## Resumen y próximos pasos

¡Enhorabuena! Has utilizado el servidor MCP de Playwright para explorar la función en un navegador real desde Copilot CLI. En resumen:

- aprendiste qué es Model Context Protocol (MCP) y cómo lo utiliza Copilot CLI;
- añadiste el servidor MCP de Playwright si no estaba disponible;
- pediste al agente que controlara un navegador y explorara la función de filtrado.

A continuación, [crearás un agente personalizado de QA][next-lesson] que reunirá la habilidad y las herramientas del navegador en una función especializada.

## Recursos

- [Qué es MCP y por qué está en boca de todos][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Añadir servidores MCP a Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
