---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando activas el modo agente de GitHub Copilot, trabaja de forma autónoma: explora el código, propone cambios, edita archivos y ejecuta comandos. Como ese trabajo se realiza en tu equipo en tiempo real, Copilot Chat en VS Code muestra cada llamada de herramienta y cada modificación de archivo a medida que ocurre. Puedes revisar cada diferencia en línea, aceptar o rechazar cambios individuales y dirigir la conversación mediante indicaciones de seguimiento para perfeccionar o ampliar el trabajo sin salir del editor.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad en tiempo real;
- revisarás y aceptarás las modificaciones propuestas;
- dirigirás al agente durante la sesión para añadir un control de modo claro junto al alto contraste.

## Escenario

El agente personalizado de accesibilidad utilizado en el [Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras el trabajo está en curso, el equipo de diseño ha solicitado una función adicional: quieren también un control de modo claro para quienes encuentren demasiado oscuro el tema predeterminado. En lugar de iniciar una conversación nueva desde cero, dirigirás la sesión existente para ampliar el trabajo.

## Supervisar el progreso de Copilot

La vista de Copilot Chat muestra cada paso que realiza el agente: los archivos que explora, los comandos que ejecuta y las modificaciones que propone. Cada modificación aparece en línea en el chat con una diferencia y los controles **Keep** y **Undo**.

1. Vuelve a la vista de Copilot Chat del ejercicio 4.
2. Mientras el agente trabaja, desplázate por el chat para observar cada llamada de herramienta. Verás lecturas de archivos, modificaciones y cualquier comando de terminal que solicite ejecutar.
3. Cuando el agente proponga modificar un archivo, aparecerá la diferencia en línea:
    - selecciona **Keep** para aceptar el cambio;
    - selecciona **Undo** para revertir el cambio y permitir que el agente haga otra revisión.
4. También puedes abrir el indicador **Files changed** situado sobre el chat para ver el conjunto completo de archivos que el agente ha modificado durante esta sesión.

> [!NOTE]
> Si una llamada de herramienta solicita permiso, por ejemplo para ejecutar un comando de terminal, el agente se detendrá y mostrará un cuadro **Allow**. Aprueba solo los comandos con los que te sientas cómodo.

5. Espera a que el agente termine de implementar el modo de alto contraste. Deberías ver un mensaje final que resuma los cambios realizados.

## Dirigir al agente para añadir el modo claro

Ahora que el modo de alto contraste está listo, ampliarás la misma conversación para añadir un control de modo claro. Como continúas en la misma sesión de chat, el agente conserva todo el contexto del trabajo anterior: los componentes modificados, el enfoque de estilos utilizado y el patrón de almacenamiento local configurado.

1. En el cuadro de entrada de Copilot Chat, envía la indicación de seguimiento siguiente:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. El agente continuará desde el punto donde se quedó, explorará los cambios ya realizados y propondrá las modificaciones necesarias para el modo claro.
3. Revisa cada modificación nueva cuando aparezca, igual que hiciste con el modo de alto contraste. Usa **Keep** o **Undo** en cada diferencia.
4. Si el agente toma una dirección que no deseas —por ejemplo, intenta refactorizar el control de modo de una manera que no te gusta— puedes detenerlo con el botón **Stop** junto al cuadro de entrada y después enviar un mensaje aclaratorio.

> [!TIP]
> Dirigir una sesión en curso es más rápido que empezar de cero. Utiliza indicaciones de seguimiento para solicitar ajustes («simplifica el CSS: utiliza variables CSS en lugar de duplicar selectores»), corregir el rumbo («no añadas un tercer control; integra el modo claro en el panel de configuración existente») o ampliar el alcance («añade también atajos de teclado para ambos controles»).

## Revisar el conjunto de trabajo

Antes de confirmar el trabajo, haz una revisión rápida de todo lo que el agente ha tocado.

1. Abre la vista **Source Control** en VS Code.
2. Revisa la lista completa de archivos modificados. Deberías ver actualizaciones en componentes de Astro, estilos y pruebas relacionadas.
3. Abre algunos archivos modificados y examina las diferencias. Confirma que se reflejan los patrones de accesibilidad del agente personalizado: atributos ARIA, navegación por teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés satisfecho, prepara y confirma los cambios desde el panel Source Control. Los publicarás en la [siguiente lección][next-lesson].

## Resumen y próximos pasos

Has utilizado el modo agente de Copilot Chat para supervisar y dirigir una sesión en curso: revisaste cada modificación de archivo al producirse, aceptaste o rechazaste cambios y enviaste indicaciones de seguimiento para ampliar el trabajo sin perder contexto.

En esta lección has explorado:

- supervisar el trabajo de un agente en tiempo real;
- aceptar y rechazar modificaciones individuales;
- dirigir una sesión mientras está en curso mediante indicaciones de seguimiento.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como solicitud de incorporación de cambios y revisarás los cambios que el agente personalizado local ha producido a lo largo del laboratorio.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
