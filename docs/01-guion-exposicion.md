# 01 - Guion de exposicion del proyecto final

Usa esta guia para preparar tu exposicion. No tienes que leerla palabra por palabra, pero si debes comprender cada punto.

## 1. Saludo e introduccion

- Nombre del estudiante o equipo: Equipo Feria Rural Digital
- Nombre del proyecto: Feria Rural Digital
- Duracion estimada de la exposicion: 5 minutos

Frase de inicio sugerida:

> Buenos dias. Hoy voy a presentar mi proyecto web final, explicar su objetivo, demostrar su funcionamiento, justificar las decisiones tecnicas tomadas y proponer mejoras para una siguiente version.

## 2. Problema o necesidad

Responde:

- Que problema o necesidad atiende el proyecto?
  El proyecto atiende la necesidad de registrar visitantes interesados en productos, talleres y actividades de una feria rural digital, y de organizar ese registro de forma clara y accesible.
- Quienes podrian beneficiarse de esta solucion?
  Beneficiarios: organizadores de ferias, participantes, comunidades rurales y estudiantes que desean documentar interesados y actividades.
- Por que es importante resolver esa necesidad?
  Es importante porque permite gestionar informacion de visitantes, mejorar la experiencia de la feria y demostrar el funcionamiento de un sistema de registro sin necesidad de un backend real.

## 3. Objetivo del proyecto

Escribe el objetivo principal.

> El objetivo de este proyecto es crear una solucion web funcional que permita registrar visitantes, validar los datos ingresados y mostrar resultados claros para una exposicion tecnica.

## 4. Tecnologias utilizadas

Explica que herramientas usaste y para que.

| Tecnologia | Explicacion breve para la exposicion |
|---|---|
| HTML | Estructura los formularios, tablas y secciones de la pagina. |
| CSS | Estiliza la interfaz y mantiene el diseño responsivo. |
| JavaScript | Controla validaciones, llamadas a la API y actualiza la interfaz dinamicamente. |
| Vite | Sirve la aplicacion localmente con recarga rapida y soporte de modulos ES. |
| JSON Server | Simula una API REST para guardar visitantes y mejoras sin backend real. |
| Bootstrap | Facilita el diseño responsivo y la compatibilidad entre dispositivos. |
| SweetAlert2 | Muestra alertas claras de exito, error y confirmacion. |
| Chart.js | Genera el grafico de intereses para explicar datos visualmente. |

## 5. Demostracion funcional

Durante la demostracion muestra:

1. La pagina principal.
2. El formulario de visitantes.
3. La validacion de un dato incorrecto.
4. El registro de un visitante correcto.
5. La tabla con datos guardados.
6. La API de JSON Server en `localhost:3001/visitantes`.
7. El dashboard con metricas y grafico.
8. La seccion de mejora continua.

## 6. Pruebas realizadas

Explica al menos tres pruebas.

| Prueba | Que querias comprobar | Resultado |
|---|---|---|
| Registro de visitante completo | Que el formulario guardara datos en JSON Server y la tabla se actualizara | Aprobada |
| Validacion de correo invalido | Que el sistema rechazara un correo mal escrito y mostrara error | Aprobada |
| Eliminacion de registro | Que la accion pidiera confirmacion y removiera el registro | Aprobada |

## 7. Errores corregidos

Menciona errores o ajustes realizados.

| Error o ajuste | Como lo corregiste | Evidencia |
|---|---|---|
| Faltaban carpetas de evidencias requeridas | Se crearon las carpetas `evidencias/*` con archivos .gitkeep | evidencia en repositorio |
| Documentos incompletos para la entrega | Se completaron `README_ENTREGA.md` y documentos de la carpeta docs | cambio en los archivos docs |

## 8. Decisiones tecnicas

Explica por que tomaste decisiones como usar Bootstrap, JSON Server o Chart.js.

Se uso JSON Server para simular un backend sin requerir un servidor real, lo que permite probar la funcionalidad de registro y eliminacion de datos. Bootstrap se utilizo para facilitar el diseño responsivo y la apariencia profesional sin escribir estilos complejos. Chart.js se uso para mostrar un grafico que ayuda a explicar mejor los resultados de los intereses registrados.

## 9. Plan de mejora continua

Presenta tres mejoras futuras con prioridad.

- Agregar autenticacion y roles para proteger accesos administrativos. Prioridad: Alta.
- Crear exportacion de registros a CSV para generar reportes. Prioridad: Media.
- Mejorar accesibilidad con ARIA y mayor contraste. Prioridad: Media.

## 10. Cierre

Frase sugerida:

> Este proyecto me permitio comprender que una entrega final no depende solo de que el codigo funcione, sino tambien de probar, documentar, explicar y proponer mejoras.
