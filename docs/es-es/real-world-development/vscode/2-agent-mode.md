---
title: "Ejercicio 2 - Añadir funcionalidad con el modo de agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso las actualizaciones más sencillas de una aplicación suelen requerir cambios en varios archivos y tareas como ejecutar pruebas. El flujo habitual de un desarrollador implica localizar los archivos necesarios, realizar los cambios, ejecutar pruebas, depurar, averiguar qué archivo falta y volver a actualizar el código. Y la lista continúa.

Para eso sirve el modo de agente de Copilot.

El modo de agente de Copilot trabaja con más autonomía en el IDE. Se comporta de forma parecida a un desarrollador: empieza por explorar la estructura del proyecto, realiza los cambios necesarios, ejecuta tareas como las pruebas y corrige automáticamente los problemas que detecta. A continuación, explora cómo utilizarlo para añadir funcionalidad al sitio.

> [!NOTE]
> Aunque sus nombres se parecen, el modo de agente y el agente en la nube ofrecen experiencias distintas. El modo de agente trabaja en el IDE y permite obtener comentarios y hacer ajustes rápidamente. El agente en la nube funciona de manera asíncrona, como un miembro del equipo, y se comunica contigo mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás a:

- utilizar el modo de agente de Copilot para explorar el proyecto, identificar archivos pertinentes y coordinar los cambios.
- implementar funcionalidades que abarquen la interfaz y la capa de datos.
- revisar los cambios y las pruebas que genere Copilot antes de combinarlos en el código.

## Escenario

A medida que crece la lista de juegos, quieres que los usuarios puedan filtrarlos por categoría y editorial. En el ejercicio anterior ya creaste un helper de editoriales; ahora completarás con Copilot el trabajo pendiente de la capa de datos, la interfaz y las pruebas.

## Ejecutar el sitio web de Tailspin Toys

Antes de realizar cambios, explora el sitio para entender cómo funciona actualmente.

El sitio web es una plataforma de financiación colectiva de juegos de mesa con una temática de desarrollo. Permite consultar juegos y ver sus detalles. Es una única aplicación Astro que genera páginas HTML estáticas durante la compilación. Las páginas consultan directamente una base de datos SQLite local desde el frontmatter mediante Drizzle ORM; no hay una API de backend independiente ni un framework de interfaz en el cliente. Los helpers de acceso a datos reutilizables están en `src/lib/`, y la interactividad se implementa con un pequeño `<script>` de Astro que utiliza las API estándar del DOM.

### Iniciar el sitio web

La tarea `npm run dev` inicia el servidor de desarrollo de Astro. Puedes ejecutarla en tu codespace de GitHub:

1. Vuelve a tu codespace. Después del ejercicio anterior, deberías estar en `main`.
2. Abre un terminal en el codespace pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio web:

   ```bash
   npm run dev
   ```

   Cuando el servidor de desarrollo de Astro esté listo, verás un mensaje con la URL, parecido a este:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un diálogo para abrir `http://localhost:4321` en el navegador, ciérralo seleccionando **x**.

5. Abre el sitio web manteniendo pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la dirección del servidor Astro, `http://localhost:4321`, en el terminal.

> [!NOTE]
> En un codespace, al seleccionar el enlace local desde el terminal, se redirige automáticamente a `https://<your-codespace-name>-4321.app.github.dev/`. Es un túnel privado al codespace, que ahora aloja el servidor web.

### Explorar el sitio web

Cuando el sitio esté en marcha, explora sus funciones principales:

- **Página de inicio**: muestra los juegos de mesa, con sus títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, se abre su página de detalles con más información, como el título, la descripción, la editorial y la categoría.

## Explorar el backlog con Copilot

> [!TIP]
> **Abrir Copilot Chat**
>
> Antes de empezar, vuelve a tu codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. El modo y el modelo varían según el ejercicio; cada paso indicará cuál debes utilizar.

La primera versión del sitio funciona, pero quieres ampliarla. Empieza por revisar el backlog. Al crear el proyecto desde la plantilla, se generó automáticamente un backlog de incidencias. Pide a GitHub Copilot que las muestre.

1. Selecciona **Agent** en el menú de agentes de la vista Chat. El agente actúa de forma autónoma: planifica e implementa cambios en varios archivos, ejecuta comandos del terminal e invoca herramientas.

   ![Captura del selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos disponibles.

> [!CAUTION]
> Los autores de este taller no muestran preferencia por un modelo concreto. Utilizamos Claude Sonnet 4.5 al preparar el taller y lo incluimos en las instrucciones para que los resultados sean relativamente coherentes. Como los LLM son probabilísticos, es normal que las sugerencias varíen respecto a los ejemplos.

> [!NOTE]
> Debido a la naturaleza probabilística de los LLM, Copilot quizá utilice un comando MCP diferente, pero debería poder completar la tarea.

3. Pide a Copilot que muestre el backlog enviándole este prompt:

   ```plaintext
   Muéstrame el backlog de incidencias de mi repositorio de GitHub. Ayúdame a priorizarlas según cuáles sean más útiles para los usuarios.
   ```

4. Selecciona **Continue** para ejecutar el comando que muestra las incidencias.
5. Revisa la lista generada.

Observa que Copilot también ha priorizado las incidencias según cuáles cree que serán más útiles para los usuarios.

## Revisar los archivos de instrucciones

Antes de pedir al agente que genere código, revisa el archivo de instrucciones que proporcionará contexto a Copilot. Utilizarás el archivo de instrucciones de [interfaz de usuario (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que explica cómo añadir funcionalidad al sitio.

1. En tu codespace, abre `.github/instructions/ui.instructions.md`.
2. Observa las directrices generales para añadir funcionalidad, entre ellas:
   - una descripción de la arquitectura.
   - principios de diseño de componentes, facilidad de prueba y accesibilidad.
   - enlaces a instrucciones para distintos tipos de archivos, incluidos Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden enlazar a otros archivos de instrucciones y a archivos del proyecto. Las rutas son relativas al archivo de instrucciones. Así se pueden reutilizar directrices, dividirlas en secciones más manejables y proporcionar ejemplos y plantillas.

## Implementar el filtrado

Para completar el filtrado habrá que hacer, como mínimo, tres cambios:

- añadir o perfeccionar la lógica restante de filtrado en la capa de datos (`src/lib/`).
- añadir o actualizar las pruebas del comportamiento de filtrado.
- actualizar la página que muestra la lista de juegos para añadir los controles de filtrado.

Además, las pruebas deben superarse antes de combinar los cambios. El modo de agente de Copilot puede encargarse de estas tareas. Añade la funcionalidad.

1. Continúa en la conversación actual de Copilot o selecciona **New Chat** para iniciar otra.
2. Selecciona **Add Context**, **Instructions** y **ui** para añadir el archivo de instrucciones.

   ![Captura de la selección del archivo de instrucciones de UI](../../../_images/ex3-select-instructions-file.png)

3. Confirma que **Agent** sigue seleccionado en el menú de agentes de la vista Chat.

   ![Captura del selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Confirma que **Claude Sonnet 4.5** sigue seleccionado como modelo.
5. Pide a Copilot que implemente la funcionalidad según la incidencia correspondiente del backlog:

   ```plaintext
   Actualiza el sitio para añadir filtros por editorial y categoría según los requisitos de la incidencia de GitHub correspondiente del backlog. Ya existe un helper de editoriales del ejercicio anterior; conserva y perfecciona ese trabajo si hace falta, y completa la capa de datos, la interfaz y las pruebas restantes. Asegúrate de que todas las pruebas se superen antes de terminar. El servidor ya está en marcha, así que no hace falta iniciarlo.
   ```

6. Observa cómo Copilot explora el proyecto y localiza los archivos pertinentes. Debería encontrar los helpers de la capa de datos, la interfaz y las pruebas, modificar los archivos y ejecutar las pruebas.

   ![Captura de Copilot explorando archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot realizará varias tareas, como explorar el proyecto, modificar archivos y ejecutar pruebas. El proceso puede tardar unos minutos según la complejidad de la tarea y del código base. Mientras tanto, quizá aparezcan los controles **Keep** y **Undo** en el editor. Cuando Copilot termine, podrás aceptar o descartar todos los cambios; no hace falta seleccionar nada mientras siga trabajando.

7. Cuando Copilot te lo pida, selecciona **Continue** para ejecutar las pruebas.

   ![Captura de Copilot Chat solicitando permiso para ejecutar pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Es posible que haya pausas y que algunas pruebas fallen. No pasa nada: Copilot alterna entre la generación de código y las pruebas hasta completar la tarea y dejar de detectar errores.

   ![Captura de una sesión completa de Copilot Chat en modo de agente](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Explora el código generado para detectar posibles problemas.

> [!CAUTION]
> Revisa siempre el código generado por Copilot o por cualquier otra herramienta de IA.

10. Vuelve al navegador donde está abierto el sitio y explora la nueva funcionalidad.
11. Cuando hayas comprobado que todo funciona y revisado el código, selecciona **Keep** en la ventana de Copilot Chat.

## Resumen y próximos pasos

¡Enhorabuena! Has utilizado el modo de agente de GitHub Copilot para añadir funcionalidad al sitio web de Tailspin Toys. Has aprendido a:

- utilizar el modo de agente de Copilot para implementar funcionalidades en la interfaz y la capa de datos.
- explorar el proyecto, identificar archivos pertinentes y coordinar los cambios.
- revisar los cambios y las pruebas generados antes de combinarlos en el código.

A continuación, [probarás la funcionalidad con el servidor MCP de Playwright][next-lesson] y abrirás una solicitud de incorporación de cambios.

### Ejercicio de exploración adicional: implementar la paginación

A medida que crezca la lista de juegos, será necesario añadir paginación. Utiliza lo aprendido en este ejercicio para pedir a Copilot que añada esta función. Ten en cuenta lo siguiente:

- sigue las prácticas recomendadas existentes, incluidos los archivos de instrucciones del proyecto.
- decide cómo quieres implementar la paginación: por ejemplo, si el usuario podrá elegir el tamaño de página o será fijo.
- proporciona a Copilot la información necesaria para implementar la solución que deseas.
- quizá tengas que iterar con Copilot, pedir cambios y proporcionar contexto. Es el flujo habitual de trabajo con Copilot.

## Recursos

- [Modos Ask, Edit y Agent de Copilot: para qué sirven y cuándo utilizarlos][choose-mode]
- [Modo de agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
