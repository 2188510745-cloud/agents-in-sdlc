---
title: "Lección 10 - Resumen y próximos pasos"
description: "Recapitula el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y los recursos adicionales."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI a lo largo de un flujo continuo con Tailspin Toys. Has:

- preparado un codespace, instalado Copilot CLI, explorado el proyecto y encontrado la incidencia de filtrado preconfigurada;
- añadido valoraciones por estrellas, revisado el resultado en un navegador reenviado y combinado manualmente tu primera solicitud de incorporación de cambios;
- partido de la incidencia de filtrado, definido el enfoque en el modo Plan, creado la función en el modo Autopilot y revisado el resultado en el modo Interactive;
- orientado al agente mediante instrucciones personalizadas, personalizado la habilidad existente `quality-checks` y utilizado esta para ejecutar pruebas unitarias, lint y comprobaciones de tipos;
- añadido el servidor Model Context Protocol (MCP) de Playwright y utilizado el navegador real para explorar el filtrado;
- creado y seleccionado un agente personalizado de aseguramiento de la calidad para evaluar requisitos, cobertura, resultados de habilidades y evidencias del navegador;
- revisado el cambio completo de filtrado y autorizado Agent Merge para su solicitud de incorporación de cambios;
- explorado comandos de barra para el contexto, los modelos, el uso compartido y la delegación opcional al agente en la nube.

## Lo que has entregado

El taller tiene dos solicitudes de incorporación de cambios clave, cada una en su propia rama a partir de `main` actualizado:

1. **Valoraciones por estrellas:** muestra la propiedad existente `starRating` y un estado explícito de sin valoración en las tarjetas de juegos.
2. **Flujo de filtrado y calidad:** implementa el filtrado, actualiza las instrucciones y aplícalas a la función, personaliza el informe de `quality-checks`, crea un perfil de QA e incluye las pruebas asociadas.

Desde la planificación del filtrado hasta la apertura de su solicitud de incorporación de cambios, utilizaste la misma conversación y rama. Hemos combinado ese trabajo en una sola solicitud para simplificar el taller.

## Distintos tipos de verificación

Has comprobado el código de varias maneras: pruebas automatizadas, inspección propia en el navegador y exploración del navegador realizada por Copilot mediante MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos y las presentó en el nuevo formato. QA reunió esos resultados con la revisión de requisitos y cobertura de pruebas antes de crear la solicitud.

Las pruebas añadidas deben cubrir lagunas reales; una ejecución de QA que no necesita nuevas pruebas puede ser correcta. Revisa el código y las evidencias antes de autorizar la combinación y actualiza las evidencias afectadas después de realizar cambios.

## Prácticas recomendadas

El contexto y las herramientas que proporcionas a Copilot determinan su trabajo. En este taller has actualizado instrucciones, personalizado una habilidad, creado un perfil de QA y configurado un servidor MCP. Reutiliza estas personalizaciones en distintas conversaciones y ajústalas a medida que cambien las necesidades de tu equipo. Las instrucciones establecen estándares; las habilidades describen tareas repetibles; los agentes personalizados definen funciones especializadas y los servidores MCP conectan herramientas externas. Revisa los cambios reales y los resultados de las herramientas, no solo el resumen del agente.

Haz coincidir el **modo y el modelo** con la tarea. Utiliza **Plan** para pensar el enfoque antes de crear, **Interactive** para mantener el control en cambios concretos y **Autopilot** para tareas bien delimitadas. Elige un modelo rápido para cambios rutinarios y uno más potente para trabajos complejos.

El contexto sigue siendo tan importante como la infraestructura. Describir claramente qué quieres crear, por qué y cómo cambia de forma significativa el resultado.

## Más por explorar

Ya has cubierto el flujo principal. Estas son algunas funciones adicionales de CLI que merece la pena consultar:

- `/review` para pedir al agente de revisión de código que analice los cambios;
- `/rubber-duck` para hablar de un problema y obtener otra perspectiva;
- `/fleet` para orquestar subtareas independientes en paralelo;
- `/worktree` para aislar una tarea independiente;
- `/delegate` para enviar una tarea al agente en la nube de Copilot.

## Próximos pasos

¡La mejor manera de mejorar con cualquier herramienta es seguir utilizándola! Úsala con código de producción, con proyectos personales y con esa pequeña aplicación que llevas años teniendo en mente pero nunca has creado. Comparte tus aprendizajes con el equipo y aprende de los suyos. Y, como siempre, explora la documentación.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, consulta el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente en la nube de Copilot][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
