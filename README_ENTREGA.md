# README de entrega final

## 1. Nombre del proyecto

Feria Rural Digital

## 2. Descripcion general

Feria Rural Digital es una pagina web para registrar visitantes interesados en productos, talleres y actividades comunitarias. El proyecto simula una base de datos local con JSON Server, presenta un dashboard con metricas y permite planificar mejoras para una version futura.

## 3. Objetivo del proyecto

El objetivo principal es demostrar un proyecto funcional que registre visitantes, valide datos de formulario, muestre registros en una tabla y explique decisiones tecnicas durante una exposicion.

## 4. Tecnologias utilizadas

| Tecnologia | Para que se uso en el proyecto |
|---|---|
| HTML | Estructurar el contenido de la pagina y formularios. |
| CSS | Estilizar la interfase, hacerla responsive y accesible. |
| JavaScript | Gestionar validaciones, peticiones a la API y actualizacion dinamica. |
| Vite | Servir el proyecto localmente de forma rapida y moderna. |
| JSON Server | Simular una API REST local para almacenar visitantes y mejoras. |
| Bootstrap | Crear la interfaz responsiva usando componentes y utilidades listas. |
| SweetAlert2 | Mostrar alertas claras de exito, advertencia y confirmacion. |
| Chart.js | Generar un grafico de datos para explicar los intereses registrados. |

## 5. Instrucciones de instalacion

```bash
npm install
```

## 6. Instrucciones de ejecucion

```bash
npm run start
```

## 7. Funcionalidades principales

1. Registro de visitantes con validacion de campos y almacenamiento en JSON Server.
2. Visualizacion de registros en una tabla y eliminacion con confirmacion.
3. Dashboard con metricas de visitantes, mejoras y pruebas, y grafico de intereses.

## 8. Pruebas realizadas

| Prueba | Resultado | Evidencia |
|---|---|---|
| Registro de visitante con datos completos | Aprobada | evidencias/pruebas/03-json-server-visitantes.png |
| Validacion de correo invalido | Aprobada | evidencias/pruebas/04-formulario-validacion.png |
| Eliminacion de registro con confirmacion | Aprobada | evidencias/pruebas/05-eliminar-registro.png |

## 9. Errores corregidos

| Error encontrado | Archivo modificado | Correccion aplicada |
|---|---|---|
| Falta de carpetas de evidencias requeridas | Creacion de carpetas `evidencias/*` | Se adicionaron .gitkeep para que el proyecto pase la revison estructural. |
| Documentacion de entrega incompleta | `README_ENTREGA.md` y docs/ | Se completaron respuestas y planes en los documentos de entrega. |

## 10. Decisiones tecnicas importantes

1. Se uso Vite para servir el proyecto localmente con recarga rapida y soporte de ES Modules.
2. Se uso JSON Server para simular un backend y permitir guardar datos sin crear un servidor real.
3. Se separo el JS en modulos para mantener el codigo organizado y facil de mantener.

## 11. Mejora continua

1. Agregar autenticacion de usuario y roles administrativos.
2. Exportar los registros a CSV o Excel para generar reportes.
3. Mejorar la accesibilidad con etiquetas ARIA y mayor contraste.

## 12. Conclusiones de aprendizaje

Al preparar este proyecto para la exposicion final aprendi a no solo desarrollar funcionalidades, sino tambien validar la experiencia, documentar decisiones tecnicas y preparar evidencias concretas para demostrar que el proyecto funciona y puede evolucionar.
