---
title: "Ejercicio 6 - Iteración sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← Lección anterior: Supervisión y gestión de agentes][previous-lesson] |
| :-- |

## Revisa el trabajo

Durante este taller has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia de usuario. Has usado el modo de agente para añadir filtros en el cliente y el servidor, el servidor Playwright MCP para probarlos manualmente en un navegador y, después, un agente personalizado para implementar funciones de accesibilidad —controles para los modos de alto contraste y claro— y has guiado la sesión en curso para ampliar el trabajo. Ahora publicarás esos cambios locales y los revisarás como lo haría tu equipo.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian al incorporar IA generativa. Sigue siendo necesario revisar de verdad todo lo que genera Copilot. Vamos a enviar los cambios de accesibilidad desde tu Codespace, abrir una solicitud de cambios y revisar el diff antes de implicar al resto del equipo.

## Publica las funciones de accesibilidad

Los controles para los modos de alto contraste y claro que implementaste con el agente personalizado de accesibilidad en los [ejercicios 4][exercise-4] y [5][exercise-5] están confirmados en tu Codespace. Vamos a enviarlos en una rama y abrir una solicitud de cambios para que el resto del equipo los revise.

1. Vuelve a tu Codespace.
2. Abre la vista **Source Control** de VS Code.
3. Confirma que los cambios de accesibilidad están confirmados. Si tienes cambios sin confirmar del ejercicio 5, prepáralos y confírmalos ahora con un mensaje descriptivo, como `Add high-contrast and light-mode toggles`.
4. Publica la rama seleccionando **Publish Branch** (o abre el menú **...** y selecciona **Push**).
5. VS Code ofrecerá abrir la nueva rama en github.com. Acepta el mensaje o ve manualmente al repositorio y selecciona **Compare & pull request** en el aviso de la rama.
6. Escribe un título claro (por ejemplo, `Add high-contrast and light-mode toggles`) y una descripción breve de los cambios y su propósito.
7. Selecciona **Create pull request**.
8. Cuando se abra la PR, selecciona la pestaña **Files changed** para revisar todo el trabajo. Presta especial atención a:
   - los componentes de interfaz para alternar entre los modos.
   - el uso del almacenamiento local para conservar las preferencias de usuario.
   - los cambios de CSS o estilo para los modos de alto contraste y claro.
   - los atributos de accesibilidad (etiquetas ARIA, navegación con el teclado, etc.).
   - el código JavaScript/TypeScript que gestiona el cambio de modo.

9. Vuelve a la pestaña **Conversation**.
10. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

    ![Aprobación y ejecución de flujos de trabajo](../../../_images/shared-approve-workflows.png)

11. Espera a que terminen los flujos de trabajo. Si todo va bien, deberían superarse.

> [!TIP]
> ¿Quieres una segunda opinión sobre el trabajo de accesibilidad? Menciona a `@copilot` en un comentario de la PR y pídele algo como «revisa esta PR para encontrar otros problemas de WCAG» o «sugiere mejoras en la navegación con el teclado». Copilot iniciará una sesión para atender el comentario.

## Ejercicio opcional: sigue explorando localmente

Trabajar de forma iterativa con un agente en el IDE es una habilidad que solo se adquiere con la práctica. Puedes probar estas ideas en sesiones posteriores desde VS Code:

- Añade un formulario de interés para las personas que apoyan el proyecto en la página de detalles del juego.
- Implementa la paginación en la página con la lista de juegos.
- Añade validación de entradas y gestión de errores a los asistentes de acceso a datos de `src/lib/`.
- Amplía el alcance del agente de accesibilidad. Por ejemplo, pídele que audite el orden del foco del teclado en todo el sitio.

## Resumen

¡Enhorabuena! Has completado el recorrido de VS Code. En este taller:

- **Has usado Playwright MCP para probar manualmente la funcionalidad.** Has añadido el servidor Playwright MCP y has dejado que Copilot controle un navegador para verificar el filtrado antes de abrir una solicitud de cambios.
- **Has dirigido el modo de agente para coordinar cambios en varias capas.** En una sesión has añadido filtros que afectan al cliente, al servidor y a las pruebas.
- **Has usado un agente personalizado.** Has seleccionado en el selector de agentes el agente orientado a la accesibilidad y has visto cómo implementaba el modo de alto contraste en el repositorio.
- **Has gestionado y guiado una sesión del agente.** Has revisado los cambios propuestos en línea, aceptado los que querías e incorporado una petición de seguimiento para el modo claro.
- **Has completado el proceso con una solicitud de cambios.** Has publicado el trabajo local y lo has revisado de principio a fin, como lo haría tu equipo.

## Revisión y siguientes pasos

Has terminado el recorrido obligatorio de VS Code. Puedes detenerte aquí; ya has completado el taller.

Si quieres conocer otras capacidades de los agentes de Copilot, los demás recorridos incluyen escenarios relacionados en distintos entornos:

- 💻 **[Recorrido de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades, un agente de QA personalizado, Playwright MCP, Agent Merge y transferencias con contexto.
- ☁️ **[Recorrido del agente en la nube](../../cloud/)**: céntrate en asignar incidencias al agente en la nube, supervisar sesiones desde la página de agentes e iterar de forma asíncrona sobre las solicitudes de cambios.

También puedes seguir desarrollando lo que has empezado. [awesome-copilot][awesome-copilot] es una buena fuente de archivos de instrucciones, agentes personalizados y habilidades que puedes adaptar a tus proyectos.

Como extensión opcional, [Opcional: Incorpora Foundry][exercise-7] utiliza VS Code y Microsoft Foundry Toolkit para preparar un modelo, desplegar Backer Concierge y conectarlo al sitio.

## Recursos

- [GitHub Copilot][github-copilot]
- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo de agente][agent-mode]

---

| [← Lección anterior: Supervisión y gestión de agentes][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
