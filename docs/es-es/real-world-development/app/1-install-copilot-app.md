---
title: "Lección 1 - Instalar la aplicación GitHub Copilot"
description: "Instala la aplicación GitHub Copilot, conecta el repositorio creado a partir de la plantilla, familiarízate con el espacio de trabajo y prueba un chat rápido."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La [**aplicación GitHub Copilot**][about-copilot-app] es una aplicación de escritorio para el desarrollo dirigido por agentes. Está basada en GitHub Copilot CLI y se integra de forma nativa con GitHub, por lo que los repositorios, las ramas y las canalizaciones de CI funcionan desde el primer momento. Está diseñada para flujos de trabajo en los que diriges varios agentes en paralelo, cada uno en su propio espacio de trabajo aislado, en lugar de hacer todo el trabajo tú mismo y automatizar tareas repetitivas. Con Node.js instalado y tu copia del proyecto preparada, el siguiente paso es instalar la aplicación y conectar ese repositorio.

En esta lección:

- instalarás la aplicación GitHub Copilot e iniciarás sesión;
- añadirás el proyecto a la aplicación desde su repositorio de GitHub;
- conocerás el espacio de trabajo, incluido el backlog que la plantilla ha creado para ti;
- probarás un chat rápido para conocer la propia aplicación.

## Escenario

Tu equipo está adoptando agentes de IA para abordar un backlog en crecimiento. La aplicación Copilot te ofrece un único lugar desde el que dirigir ese trabajo: elegir incidencias, ejecutar agentes, revisar cambios y combinar solicitudes de incorporación de cambios. Esta lección te permitirá instalarla y conectarla, y aprender a iniciar una conversación sobre el proyecto.

> [!NOTE]
> Se requiere un plan elegible de Copilot: Copilot Free, Copilot Student o cualquier plan de pago (Pro, Pro+, Business o Enterprise). Si utilizas Copilot Business o Copilot Enterprise, el administrador debe mantener habilitada la directiva **GitHub Copilot app**.

## Instalar y configurar la aplicación GitHub Copilot

El primer paso para utilizar la aplicación GitHub Copilot es, como cabe imaginar, instalarla. Hay versiones disponibles para Windows, macOS y Linux. Vamos a instalarla, autenticarnos y añadir nuestro repositorio de Tailspin Toys.

1. En un navegador, abre la [página de inicio de la aplicación GitHub Copilot][download-app].
2. Descarga la aplicación correspondiente a tu plataforma y sigue las instrucciones de la página de inicio.
3. Abre la aplicación después de instalarla.
4. Selecciona **Sign in to GitHub** y sigue las indicaciones para iniciar sesión con una cuenta de GitHub.com o GHE.com. Si utilizas GitHub Enterprise Cloud con residencia de datos, elige **GitHub Enterprise Cloud** e introduce el nombre de host `*.ghe.com` cuando se solicite.

   Si utilizas GitHub Enterprise Server, primero completa la incorporación con tu cuenta en la nube. Después, abre **Settings**, selecciona **Accounts**, selecciona **Add account** y elige **GitHub Enterprise Server**. Sigue las indicaciones para autorizar la aplicación en el navegador, como se describe en la [guía de inicio de sesión en Enterprise Server][ghes-sign-in].

5. Si la incorporación ofrece seleccionar repositorios, elige el repositorio Tailspin Toys que has creado a partir de la plantilla. También puedes omitir la selección y añadir el proyecto después de completar la incorporación.
6. Elige un tema cuando se solicite y finaliza la incorporación.
7. Busca tu repositorio en **Sessions** de la barra lateral. Si ya aparece, no hace falta añadirlo de nuevo.
8. Si el repositorio todavía no está conectado, selecciona **+** junto a **Sessions** para crear una nueva sesión y, después, selecciona **Add GitHub repository**. Utiliza el propietario y el nombre del repositorio que anotaste en la lección de requisitos previos.
9. Confirma que el repositorio aparece en la barra lateral. En la disposición utilizada aquí, las carpetas de repositorio como `tailspin-toys` se agrupan bajo **Sessions**, con las sesiones individuales debajo de cada repositorio.

## Familiarizarte con el espacio de trabajo

Con el proyecto conectado, dedica un momento a conocer el entorno. La aplicación organiza todo en varias áreas de la barra lateral:

- **New**: como cabe esperar, desde aquí puedes iniciar una nueva sesión de chat con Copilot.
- **Pull requests**: tus solicitudes de incorporación de cambios, disponibles mediante la integración nativa de GitHub de la aplicación. Desde aquí puedes examinar y filtrar solicitudes, comprobar el estado de CI y revisarlas sin salir de la aplicación.
- **Issues**: tus incidencias, disponibles del mismo modo. Desde aquí puedes examinarlas y filtrarlas e iniciar una sesión desde una incidencia.
- **Automations**: tareas de agente guardadas que se ejecutan según una programación o bajo demanda. Son útiles para gestionar listas de tareas, realizar mantenimiento periódico del proyecto o delegar otras tareas tediosas. El resumen enlaza a ellas como siguiente paso, no como otro ejercicio del taller.
- **Customize**: añade funciones a la aplicación Copilot mediante servidores MCP, plugins, habilidades y otros componentes. Lo utilizarás para configurar Playwright MCP.
- **Chats**: conversaciones ligeras para preguntas y lluvias de ideas que no necesitan una rama ni un espacio de trabajo propio. Esta sección aparece después de iniciar tu primer chat. Si no está visible, selecciona **+** junto a **Sessions** para iniciar el primer chat.
- **Sessions**: agrupa las carpetas de repositorio y sus sesiones de agente. Selecciona un repositorio, como `tailspin-toys`, para abrir la vista del repositorio o una sesión situada debajo para volver a esa conversación. Cada sesión se ejecuta en su propio espacio de trabajo aislado, por lo que puedes ejecutar varias a la vez sin que sus cambios colisionen. Iniciarás tu primera sesión al añadir las valoraciones por estrellas.

A lo largo del taller explorarás el espacio de trabajo.

> [!TIP]
> Cuando tengas dudas, pregunta a Copilot. Si no sabes cómo hacer algo o si es posible, puedes preguntarle y te ayudará a orientarte.

### Encontrar el backlog inicial

Es probable que no exista ningún proyecto sin backlog y Tailspin Toys no es una excepción. Vamos a explorar el backlog creado cuando generaste el repositorio a partir de la plantilla.

1. En la barra lateral, selecciona la carpeta del repositorio Tailspin Toys situada bajo **Sessions**, no una sesión individual que aparezca debajo. Después selecciona **Issues** en la navegación superior del repositorio.
2. Busca estas incidencias por su título, sin asumir cuál es su número:

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Selecciona una incidencia para leer sus detalles. Cada incidencia también sirve como punto de partida para una sesión de agente. Partirás de la incidencia de filtrado después de completar un primer cambio rápido.

> [!NOTE]
> Las listas de elementos de **Issues** y **Pull requests** se filtran automáticamente para mostrar solo elementos de los repositorios que has añadido a la aplicación Copilot. ¿Quieres ver elementos de otros repositorios? Añádelos a la aplicación.

## Probar un chat rápido

Una buena forma de familiarizarte con la aplicación es utilizarla para conocer la *propia aplicación*, y un **chat rápido** es exactamente la herramienta adecuada. Los chats rápidos permiten hacer una pregunta o plantear ideas sin crear una rama ni un worktree, por lo que son perfectos para una consulta breve y desechable: no requiere una sesión.

1. En la barra lateral, selecciona **+** junto a **Chats** para abrir un chat nuevo. Si **Chats** todavía no está visible, selecciona **+** junto a **Sessions** para iniciar tu primer chat; después aparecerá **Chats**.
2. Pregunta a la aplicación cómo funcionan sus sesiones:

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. Lee la respuesta en la vista de conversación. Verás que cada sesión se ejecuta en su propio worktree de Git aislado, el detalle que permite ejecutar varios agentes en paralelo sin que sus cambios colisionen. Puedes continuar la conversación o iniciar un chat nuevo en cualquier momento.

## Resumen y próximos pasos

¡Enhorabuena! Has instalado la aplicación GitHub Copilot, conectado tu proyecto y explorado el espacio de trabajo. Has aprendido a:

- instalar la aplicación e iniciar sesión en GitHub;
- añadir un proyecto desde su repositorio de GitHub;
- familiarizarte con el espacio de trabajo y encontrar el backlog inicial en **Issues**;
- utilizar un chat rápido para hacer una consulta breve y desechable.

A continuación, [iniciarás tu primera sesión de agente][next-lesson] y la utilizarás para mostrar una valoración por estrellas en las tarjetas de juegos.

## Recursos

- [Acerca de la aplicación GitHub Copilot][about-copilot-app]
- [Introducción a la aplicación GitHub Copilot][getting-started]
- [Trabajar con sesiones de agente en la aplicación GitHub Copilot][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
