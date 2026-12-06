---
title: "Ejercicio 2 - Modo agente"
description: "Utiliza el modo agente de Copilot en Visual Studio Code."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso las actualizaciones más sencillas suelen requerir cambios en varios archivos y ejecutar tareas como las pruebas. El flujo de trabajo de desarrollo puede implicar localizar los archivos necesarios, hacer los cambios, ejecutar pruebas, depurar, averiguar qué archivo falta y volver a modificarlo. La lista continúa.

Para eso está el modo agente de Copilot.

El modo agente trabaja de forma autónoma en el IDE: explora la estructura del proyecto, realiza cambios, ejecuta tareas como las pruebas y corrige automáticamente los problemas que encuentra. Veamos cómo utilizarlo para añadir una funcionalidad al sitio.

> [!NOTE]
> Aunque los nombres se parecen, el modo agente y el agente en la nube ofrecen experiencias distintas. El modo agente trabaja en el IDE y permite interacciones y ciclos de comentarios rápidos. El agente en la nube trabaja de forma asíncrona, como una persona del equipo, mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo:

- el modo agente de Copilot puede explorar el proyecto, identificar archivos pertinentes y coordinar cambios.
- el modo agente puede implementar funcionalidades en la interfaz y la capa de datos.
- revisar los cambios y las pruebas generados por Copilot antes de combinarlos.

## Escenario

A medida que crece la lista de juegos, quieres permitir el filtrado por categoría y editor. En el ejercicio anterior ya creaste una función auxiliar de editores; ahora completarás con el modo agente los cambios restantes en la capa de datos, la interfaz y las pruebas.

## Ejecutar el sitio web de Tailspin Toys

Antes de hacer cambios, explora el sitio para conocer sus funciones actuales.

Tailspin Toys es una plataforma de financiación colectiva de juegos de mesa con temática de desarrollo. Permite mostrar juegos y sus detalles. Es una única aplicación Astro que genera páginas HTML estáticas durante la compilación. Las páginas consultan directamente una base de datos SQLite local mediante Drizzle ORM; no hay una API independiente ni un marco de trabajo de interfaz del lado del cliente. Las funciones de acceso a datos reutilizables están en `src/lib/` y la interactividad se implementa con scripts `<script>` de Astro acotados que utilizan las API estándar del DOM.

### Iniciar el sitio web

El comando `npm run dev` inicia el servidor de desarrollo de Astro.

1. Vuelve a tu Codespace. Después del ejercicio anterior, deberías estar en `main`.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y selecciona una rama para el filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio:

   ```bash
   npm run dev
   ```

   Cuando el servidor Astro esté listo, mostrará una URL parecida a `http://localhost:4321`.

> [!NOTE]
> Si aparece un cuadro de diálogo para abrir `http://localhost:4321` en un navegador, ciérralo seleccionando **x**.

5. Abre el sitio manteniendo pulsada <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la dirección del servidor Astro en el terminal.

> [!NOTE]
> En Codespaces, al seleccionar el enlace localhost en el terminal se redirige a una dirección privada como `https://<your-codespace-name>-4321.app.github.dev/`.

### Explorar el sitio web

Las funciones principales incluyen:

- **Página de inicio**: muestra juegos de mesa con títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, muestra más información, como título, descripción, editor y categoría.

## Explorar el backlog con Copilot

> [!TIP]
> **Abrir Copilot Chat**
>
> Vuelve al Codespace, abre Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo varían según el ejercicio; las instrucciones indicarán qué seleccionar.

La aplicación ya funciona, pero queremos añadir capacidades. El repositorio creado a partir de la plantilla incluye un backlog de incidencias. Pide a Copilot que lo muestre.

1. En el selector de agentes de Chat, selecciona **Agent**, que puede planificar e implementar cambios en varios archivos, ejecutar comandos y utilizar herramientas.

   ![Selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos.

> [!CAUTION]
> Esto no expresa una preferencia por un modelo concreto. Se incluye el modelo usado al crear el taller para que las sugerencias sean relativamente coherentes. Los modelos de lenguaje son probabilísticos y los resultados pueden diferir; es normal.

> [!NOTE]
> Debido a la naturaleza probabilística de los modelos de lenguaje, Copilot puede utilizar un comando MCP diferente, pero debería completar la tarea.

3. Envía esta indicación:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para permitir que se enumeren las incidencias.
5. Revisa la lista generada.

Copilot también habrá priorizado las incidencias según lo que considera más útil para los usuarios.

## Revisar los archivos de instrucciones

Antes de pedir al agente que genere código, revisa el archivo de instrucciones que proporciona contexto. Utilizarás el archivo de [interfaz de usuario (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que explica cómo añadir funciones al sitio.

1. En tu Codespace, abre `.github/instructions/ui.instructions.md`.
2. Revisa las directrices sobre la arquitectura, el diseño de componentes, las pruebas, la accesibilidad y los enlaces a instrucciones específicas para Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden enlazar a otros archivos de instrucciones y a archivos del proyecto. Las rutas son relativas al archivo de instrucciones, lo que permite reutilizar contenido, dividir conjuntos complejos y proporcionar ejemplos.

## Implementar el filtrado

Para completar el filtrado, hay que modificar al menos tres partes:

- añadir o ajustar la lógica restante en la capa de datos (`src/lib/`).
- añadir o actualizar pruebas para el filtrado.
- añadir la interfaz de filtrado a la página de listado de juegos.

Las pruebas deben superarse antes de combinar los cambios. El modo agente puede encargarse de estas tareas.

1. Continúa la conversación actual o selecciona **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui** para añadir el archivo de instrucciones.

   ![Seleccionar las instrucciones de interfaz de usuario](../../../_images/ex3-select-instructions-file.png)

3. Confirma que el agente **Agent** siga seleccionado.
4. Confirma que el modelo seleccionado sea **Claude Sonnet 4.5**.
5. Pide a Copilot que implemente la funcionalidad según la incidencia relacionada:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot explora el proyecto, localiza los archivos de la capa de datos, la interfaz y las pruebas, modifica los archivos y ejecuta las pruebas.

   ![Copilot explora los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot puede tardar varios minutos en explorar, editar y ejecutar pruebas. Durante el proceso quizá aparezcan los botones **Keep** y **Undo**. No hace falta seleccionarlos hasta que Copilot termine.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.
8. Puede que haya pausas o que fallen algunas pruebas mientras Copilot itera entre generar código y probarlo.

   ![Sesión completa en el modo agente de Copilot](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Revisa el código generado para detectar problemas.

> [!CAUTION]
> Revisa siempre el código generado por Copilot o cualquier otra herramienta de IA.

10. Vuelve al navegador donde se ejecuta el sitio y prueba la funcionalidad.
11. Cuando hayas confirmado que funciona y revisado el código, selecciona **Keep** en Copilot Chat.

## Resumen y pasos siguientes

Has utilizado el modo agente para añadir funciones al sitio de Tailspin Toys. Has aprendido cómo:

- implementar funciones en la interfaz y la capa de datos.
- explorar el proyecto, identificar archivos pertinentes y coordinar cambios.
- revisar los cambios y las pruebas generados antes de combinarlos.

A continuación, [probarás la funcionalidad con MCP de Playwright][next-lesson] y abrirás una solicitud de incorporación de cambios.

### Ejercicio adicional: implementar paginación

Cuando crezca la lista de juegos, puede que necesite paginación. Utiliza lo aprendido para pedirle a Copilot que la implemente. Sigue las instrucciones existentes, decide si el tamaño de página se podrá cambiar o será fijo y proporciona el contexto necesario. Es normal iterar y pedir cambios.

## Recursos

- [Modos ask, edit y agent de Copilot][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
