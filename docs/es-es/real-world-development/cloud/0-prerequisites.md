---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de empezar los ejercicios del agente en la nube de Copilot, prepara tu entorno. Crearás tu propia copia del repositorio de Tailspin Toys y un [codespace][codespaces] para editar archivos de instrucciones y revisar el trabajo del agente.

## Preparar el repositorio del taller

Crea una instancia a partir de la [plantilla del repositorio][template-repository]. La copia contendrá todos los archivos necesarios para el taller.

1. En una ventana nueva del navegador, abre la [plantilla de Tailspin Toys][tailspin-template].
2. Selecciona **Use this template** y luego **Create a new repository**.

    ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si participas en un evento dirigido por GitHub o Microsoft, sigue las instrucciones de los responsables. En otro caso, crea el repositorio en una organización en la que tengas acceso a GitHub Copilot.

    ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta del repositorio (**organization-or-user-name/repository-name**) porque la utilizarás durante el taller.

## Crear un codespace

Los [GitHub Codespaces][codespaces] son entornos de desarrollo basados en la nube que permiten escribir, ejecutar y depurar código desde el navegador.

1. Abre el repositorio recién creado.
2. Selecciona el botón verde **Code**.

    ![Botón Code](../../../_images/ex0-code-button.png)

3. Selecciona la pestaña **Codespaces** y luego el botón **+** para crear un codespace.

    ![Crear un codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> Devolverás a este codespace en ejercicios posteriores. Por ahora, déjalo abierto en una pestaña del navegador.

> [!NOTE]
> Este taller está diseñado para ejecutarse en un codespace o en un [contenedor de desarrollo][dev-containers]. Ambas opciones incluyen las dependencias necesarias para una experiencia fluida.

## Resumen

Ya tienes una copia del repositorio y has iniciado la creación del codespace que utilizarás junto al agente en la nube de Copilot.

## Siguiente paso

Continúa con el [ejercicio 1: Instrucciones personalizadas][next-lesson].

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[next-lesson]: ../1-custom-instructions/
