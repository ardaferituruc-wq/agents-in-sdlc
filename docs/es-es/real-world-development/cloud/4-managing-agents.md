---
title: "Ejercicio 4 - Gestión de agentes"
description: "Supervisa y dirige las sesiones de los agentes."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios has pedido al agente de Copilot en la nube que realice tres tareas distintas para mejorar la experiencia de usuario y añadir funcionalidades. Aunque trabaja de forma asíncrona y autónoma, es importante supervisar estas tareas.

Hay varias herramientas para gestionar las tareas asignadas al agente, entre ellas la [página de agentes][agents-page] de GitHub.com. Desde este centro de control puedes ver las tareas de los agentes que tienen solicitudes de incorporación de cambios (PR) abiertas, revisar sus acciones y orientar una sesión que sigue en curso.

En esta lección:

- explorarás la página de agentes para supervisar sus tareas en la nube.
- orientarás una sesión en curso para pedir una funcionalidad adicional.

## Escenario

Después de asignar al agente la tarea de crear un modo de alto contraste, el equipo decide añadir también un modo claro. Como ya se están actualizando los estilos y se está incorporando un selector de modo, parece lógico incluir esa funcionalidad. Orientarás el trabajo del agente para que añada el modo claro además del modo de alto contraste.

## Revisar las tareas del agente de Copilot en la nube

Veamos el estado actual de las tareas que tiene asignadas el agente.

1. Abre la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa las tareas del panel principal y del panel izquierdo. Deberías encontrar las que has asignado a Copilot, entre ellas:
   - actualizar la documentación del código base.
   - generar API para modificar juegos.
   - añadir un modo de alto contraste al sitio web.
3. Selecciona una tarea en curso y revisa las acciones que ha realizado Copilot, por ejemplo:
   - obtener el código del repositorio.
   - preparar el entorno de trabajo.
   - configurar servidores MCP.
   - realizar distintas acciones para completar la tarea.

> [!NOTE]
> Las acciones mostradas varían según el estado del trabajo de Copilot y el enfoque que haya elegido.

4. Observa también el panel de PR, que aparece a la derecha y permite ver la solicitud y los archivos modificados.

## Orientar el trabajo del agente en la nube

Ya has visto las tareas activas. Ahora pide a Copilot que añada el selector de modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con el modo de alto contraste. El título exacto dependerá del nombre que le haya asignado Copilot y del estado del trabajo.

   ![Sesión de accesibilidad en el centro de control](../../../_images/ex6-accessibility-session.png)

2. Espera unos minutos hasta que la sesión indique que ha terminado la configuración y ha empezado a trabajar. Lo sabrás cuando empiecen a aparecer mensajes similares a los que se muestran en el ejemplo.
3. En el cuadro **Steer active session while Copilot is working**, escribe esta indicación:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Cuadro de diálogo para orientar la tarea activa del agente en la nube](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar la indicación.
5. Observa cómo Copilot la confirma y la añade al flujo de trabajo.

## Dejar que Copilot trabaje

Copilot incorporará la nueva solicitud a la tarea cuando termine el paso que estaba ejecutando al recibir el mensaje.

El trabajo tardará varios minutos. Puedes aprovechar el tiempo para reflexionar sobre lo que has aprendido hasta ahora.

## Resumen y pasos siguientes

En esta lección has explorado la página de agentes de Copilot, el centro de control para supervisar y orientar las tareas del agente en la nube. Permite seguir las tareas activas y completadas, revisar el trabajo y cambiar el alcance o añadir indicaciones a las tareas en curso.

Has aprendido:

- a utilizar el centro de control y la página de agentes para supervisar las tareas del agente en la nube.
- a redirigir una sesión en curso para solicitar funcionalidad adicional.

Mientras Copilot termina de trabajar en las funciones de accesibilidad, puedes [iterar sobre las solicitudes de incorporación de cambios que ha creado][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Lección siguiente: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
