---
title: "Lección 12 - Publicar el sitio con GitHub Pages"
description: "Usa la aplicación GitHub Copilot para configurar un flujo de trabajo de Pages, revisar su solicitud de extracción y comprobar la aplicación Space Quiz activa."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Dale a Space Quiz una presencia pública mediante GitHub Pages. Copilot puede preparar el flujo de trabajo y guiar el despliegue, pero tú eres responsable de revisar los cambios y confirmar que el sitio esté activo.

En esta lección vas a:

- pedir a Copilot que configure un despliegue con GitHub Pages;
- revisar el flujo de trabajo y la solicitud de extracción antes de fusionarlos;
- seguir el despliegue y comprobar el sitio publicado.

## Escenario

Space Quiz ya está en un repositorio de GitHub, pero sus usuarios todavía necesitan una manera sencilla de probarlo. Publicar el sitio de un único archivo con GitHub Pages lo hace accesible desde una URL pública sin añadir un servidor ni una dependencia de runtime.

## Pedir a Copilot que prepare el despliegue

> [!WARNING]
> Crear una solicitud de extracción puede confirmar y enviar cambios. Revisa la configuración de aprobaciones y el repositorio de destino antes de enviar esta solicitud. Con **Aprobar todo**, no esperes una confirmación independiente.

En la sesión de la aplicación Copilot para `space-quiz`, envía esta solicitud:

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## Revisar el flujo de trabajo y la solicitud de extracción

1. Confirma que el README se añade solo si el repositorio todavía no tiene uno.
2. Revisa los cambios de la solicitud de extracción, incluidos los pasos de compilación y despliegue del flujo de trabajo, los desencadenadores y los permisos.
3. Confirma que el flujo de trabajo se despliega desde la rama predeterminada, no desde una solicitud de extracción sin fusionar.
4. Solicita las correcciones necesarias y revisa el nuevo diff. Espera a que superen las comprobaciones necesarias de la solicitud de extracción antes de autorizar la fusión.

## Autorizar la fusión y el despliegue

> [!WARNING]
> La siguiente solicitud autoriza al agente a fusionar la solicitud de extracción revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíala solo después de completar la revisión y confirmar el repositorio y la solicitud de extracción. La configuración de aprobaciones puede permitir estas acciones sin otra solicitud de confirmación.

Sustituye `<PR_NUMBER>` por el número de la solicitud de extracción que revisaste y envía esta solicitud por separado:

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![Diagrama de tres etapas: una solicitud de extracción fusionada de space-quiz; una ejecución correcta de GitHub Actions para desplegar el sitio web con los pasos Compilar sitio web, Cargar artefacto y Desplegar en Pages; y la aplicación Space Quiz activa en yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Verificar el despliegue

1. Sigue la ejecución de despliegue de GitHub Actions hasta que termine correctamente.
2. Abre la URL indicada y confirma que Space Quiz se carga.

Si el agente no puede habilitar Pages ni fusionar la solicitud de extracción, sigue las instrucciones específicas que te proporcione. No consideres completa la tarea hasta que el despliegue haya finalizado y el sitio activo se cargue.

## Resumen y próximos pasos

Space Quiz ya está disponible como sitio activo y has comprobado el despliegue en lugar de confiar en el informe del agente. Continúa con la [lección 13: Revisión y próximos pasos][next-lesson].

[next-lesson]: ../13-review/
