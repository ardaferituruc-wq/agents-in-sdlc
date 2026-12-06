---
title: "Ejercicio 5 - Iteración"
description: "Revisa el trabajo del agente e itera sobre los resultados."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisar el trabajo

Durante el taller has utilizado GitHub Copilot para varias tareas: añadir documentación al código, crear una funcionalidad de juegos relacionados para que el equipo de diseño pueda iterar y añadir funciones de accesibilidad, incluidos los modos de alto contraste y claro. Revisa los cambios y, si hace falta, proporciona comentarios a Copilot para mejorarlos.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian con la IA generativa. Siempre hay que revisar el código generado y seguir el proceso habitual de desarrollo. Revisaremos las propuestas de Copilot para la documentación, los juegos relacionados y la accesibilidad antes de solicitar la revisión del resto del equipo.

## Seguridad y agente de Copilot en la nube

Como el agente trabaja de forma asíncrona y sin supervisión, existen restricciones de seguridad:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura **únicamente** a la rama que utiliza para el código.
- El agente se ejecuta en GitHub Actions, en un entorno independiente y efímero.
- Una persona debe aprobar los flujos de trabajo de GitHub Actions antes de ejecutarlos.
- De forma predeterminada, el [acceso a recursos externos está limitado][agent-firewall], incluidos los servidores MCP.

## Revisar la documentación generada

Empieza por la primera solicitud de incorporación de cambios (PR) generada por el agente: la documentación del código. La revisarás desde la interfaz habitual de PR de GitHub.com.

> [!NOTE]
> Es posible que veas una advertencia de que el cortafuegos bloqueó a GitHub Copilot. Es lo esperado, ya que el acceso a recursos externos —incluidos los servidores MCP— está limitado de forma predeterminada. Si quieres, puedes [personalizar o desactivar el cortafuegos del agente][agent-firewall].

1. Vuelve al repositorio en github.com.
2. Selecciona **Pull Requests** para ver la lista.
3. Abre la solicitud titulada, por ejemplo, **Add missing documentation**.

> [!NOTE]
> Si Copilot sigue trabajando, la PR incluirá la etiqueta **[WIP]**. Espera a que termine; puede tardar varios minutos.

4. Cuando la PR esté lista, selecciona **Files changed** y revisa los cambios.

   ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Examina el código actualizado, que incluirá comentarios TSDoc y otra documentación. Los cambios exactos pueden variar. Busca los comentarios TSDoc, las convenciones de TypeScript y los encabezados de comentario; estas reglas proceden de las instrucciones personalizadas que revisaste al principio del ejercicio 1.
6. Cuando hayas revisado los cambios, vuelve a **Conversation** y desplázate hacia abajo.
7. Comprueba si hay flujos de trabajo pendientes de aprobación.
8. Si los hay, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Los flujos aparecerán en la sección de comprobaciones de la PR. Cuando terminen, las comprobaciones del proyecto deberían superarse para la aplicación Astro. Puede tardar unos minutos.

## Solicitar cambios a GitHub Copilot

Puedes mencionar a Copilot en comentarios de la PR, igual que a otras personas del equipo, o añadir comentarios en línea al código. Copilot los verá y abrirá otra sesión para resolverlos. Como los resultados no son deterministas, no hay una indicación única que debas utilizar. Puedes pedir, por ejemplo:

- añadir encabezados de comentario al principio de cada archivo de código para explicar su función.
- añadir comentarios TSDoc a archivos TypeScript y Astro.
- crear un README que describa la estructura de la aplicación Astro.

1. Añade un comentario solicitando un cambio en la documentación generada y menciona a **@copilot**. Puedes utilizar una de las ideas anteriores u otra petición relacionada con la documentación.
2. Selecciona **View Session** para observar cómo Copilot inicia otra sesión y realiza los cambios.
3. Selecciona **Back to pull request** para volver a la solicitud.

   ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot termine, aparecerá un commit nuevo en la PR.
5. Selecciona **Files changed** para revisar los cambios. Puedes iterar hasta que estés conforme. Después, marca la PR como lista para revisión y combínala en la rama principal.

![Marcar la PR como lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisar la funcionalidad de juegos relacionados

Vuelve a la PR que Copilot creó para mostrar juegos relacionados en la página de detalles.

1. Vuelve al repositorio en GitHub.com y selecciona **Pull Requests**.
2. Abre la PR titulada, por ejemplo, **Show related games on the game details page**.
3. Selecciona **Files changed** y revisa el código generado.
4. Cuando termines, vuelve a **Conversation** y desplázate hacia abajo para comprobar si hay flujos de trabajo pendientes de aprobación.
5. Si los hay, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

6. Comprueba que las comprobaciones del proyecto para la aplicación Astro terminen correctamente.
7. **Opcional:** cambia a la rama de Copilot en tu Codespace y prueba manualmente la funcionalidad. Sustituye `<branch-name>` por la rama creada por Copilot, por ejemplo, `copilot/fix-8`:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot ha creado la funcionalidad. Puedes pedirle cambios mediante un comentario nuevo en **Conversation**; por ejemplo, ajustar el número de juegos relacionados o añadir encabezados de comentario y comentarios TSDoc. Recuerda que esta tarea se asignó antes de actualizar las instrucciones personalizadas. Copilot verá el comentario e iniciará otra sesión.

## Revisar las funciones de accesibilidad

Por último, revisa las funciones implementadas con el agente personalizado de accesibilidad: el modo de alto contraste solicitado en el ejercicio 3 y el modo claro solicitado desde el centro de control en el ejercicio 4.

1. Vuelve al repositorio en GitHub.com, selecciona **Pull Requests** y abre la PR titulada, por ejemplo, **Add high contrast mode to website**.

> [!NOTE]
> Si Copilot sigue trabajando, la PR tendrá la etiqueta **[WIP]**. Espera a que termine.

2. Selecciona **Files changed** y revisa la implementación. Presta atención a:
   - los controles para cambiar de modo.
   - el uso de almacenamiento local para conservar las preferencias.
   - los estilos de los modos de alto contraste y claro.
   - los atributos de accesibilidad, como etiquetas ARIA y navegación con teclado.
   - el código JavaScript/TypeScript que gestiona los modos.
3. Vuelve a **Conversation** y comprueba si hay flujos de trabajo pendientes de aprobación.
4. Si los hay, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

5. Confirma que las comprobaciones de la aplicación Astro se completen correctamente.
6. **Opcional:** cambia a la rama creada por Copilot desde tu Codespace y prueba los modos de accesibilidad:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   Inicia la aplicación y comprueba en el navegador los selectores de alto contraste y modo claro, y que las preferencias se conservan al recargar la página.

El agente personalizado de accesibilidad ha ayudado a Copilot a implementar las funciones siguiendo prácticas recomendadas. Si detectas problemas o mejoras de accesibilidad, menciona a **@copilot** en un comentario, como hiciste con las otras PR.

## Ejercicio opcional: seguir delegando

El agente en la nube resulta útil cuando puede ocuparse de elementos reales del backlog mientras tú haces otra cosa. Para practicar, crea más incidencias en el repositorio y asígnaselas a Copilot. Algunas ideas:

- crear un formulario para que las personas indiquen su interés en un juego.
- añadir paginación a la lista de juegos.
- validar las entradas y gestionar errores en las funciones auxiliares de acceso a datos.

## Resumen

Has completado el taller del agente en la nube. En las lecciones:

- has revisado los archivos de instrucciones que incluye el repositorio para observar su efecto en el trabajo del agente.
- has asignado incidencias al agente y observado cómo prepara el entorno, planifica y trabaja de forma asíncrona.
- has creado y utilizado un agente personalizado de accesibilidad para añadir modos de alto contraste y claro.
- has utilizado la página de agentes de Copilot como centro de control para supervisar y orientar la sesión.
- has revisado e iterado sobre las PR, mencionando a `@copilot` para solicitar cambios y aprobando los flujos de trabajo.

## Revisión y siguientes pasos

Has completado el taller del agente en la nube. Para seguir explorando, puedes probar otros entornos:

- **[Taller de VS Code](../../vscode/)**: explora el modo agente de Copilot Chat y la integración MCP en el IDE.
- **[Taller de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con Plan y Autopilot, habilidades de agente, un agente QA personalizado, MCP de Playwright, Agent Merge y el comando `/delegate` para volver a delegar en el agente en la nube.

En tu propio repositorio, también puedes:

- asignar al agente una incidencia de refactorización o cobertura de pruebas.
- crear un agente personalizado para otro ámbito.
- configurar `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para el flujo de configuración del agente][cloud-agent-best-practices]
- [Configurar el cortafuegos del agente en la nube][agent-firewall]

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
