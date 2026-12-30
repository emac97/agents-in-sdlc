---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de empezar los ejercicios de VS Code, prepara tu entorno. Crearás una copia del repositorio de Tailspin Toys, un [codespace][codespaces] y comprobarás que GitHub Copilot Chat funciona en el editor.

## Preparar el repositorio del taller

1. En una ventana nueva del navegador, abre la [plantilla de Tailspin Toys][tailspin-template].
2. Selecciona **Use this template** y luego **Create a new repository**.

    ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si participas en un evento dirigido por GitHub o Microsoft, sigue las instrucciones de los responsables. En otro caso, crea el repositorio en una organización en la que tengas acceso a GitHub Copilot.

    ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta del repositorio creada porque la utilizarás durante el taller.

> [!NOTE]
> **Tu lista de tareas está lista**
>
> Al crear el repositorio a partir de la plantilla, se genera automáticamente una lista de incidencias de GitHub. Trabajarás con estas incidencias durante el taller; no necesitas crear ninguna por tu cuenta.

## Crear un codespace

[GitHub Codespaces][codespaces] permite escribir, ejecutar y depurar código desde el navegador con un entorno de desarrollo completo.

1. Abre el repositorio recién creado.
2. Selecciona el botón verde **Code**.

    ![Botón Code](../../../_images/ex0-code-button.png)

3. Selecciona la pestaña **Codespaces** y luego el botón **+**.

    ![Crear un codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> Devolverás a este codespace en futuros ejercicios. Por ahora, déjalo abierto.

> [!NOTE]
> Este taller puede ejecutarse en un codespace o en un [contenedor de desarrollo][dev-containers]. Ambas opciones incluyen los requisitos previos necesarios.

## Usar GitHub Copilot Chat y el modo agente

El modo agente requiere la extensión GitHub Copilot Chat. Normalmente ya estará instalada en el codespace.

> [!TIP]
> Si no tienes instalada la extensión, puedes [instalarla desde Visual Studio Code Marketplace][copilot-chat-extension]. También puedes abrir la vista de extensiones, buscar **GitHub Copilot Chat** y seleccionar **Install**.

1. Vuelve al codespace.
2. Si Copilot Chat no aparece a la derecha del editor, selecciona el icono de Copilot Chat en la parte superior.
3. Escribe «Hello world» en la ventana de Copilot Chat y pulsa Intro.
4. Si aún no te has autenticado, inicia sesión con tu cuenta de GitHub.

    ![Ejemplo de autenticación de Copilot Chat](../../../_images/ex1-copilot-authentication.png)

## Resumen

Ya tienes una copia del repositorio y has preparado el entorno para escribir código con Copilot.

## Siguiente paso

Continúa con el [ejercicio 1: Instrucciones personalizadas][next-lesson].

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
