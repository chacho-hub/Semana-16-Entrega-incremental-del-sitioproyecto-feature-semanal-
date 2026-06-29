# 02 - Decisiones tecnicas del proyecto

Argumentar una decision tecnica significa explicar por que elegiste una herramienta, estructura o solucion. No escribas solo que usaste algo; explica por que fue util.

## Tabla de decisiones

| Decision tecnica | Por que la tome | Beneficio para el proyecto | Evidencia o archivo relacionado |
|---|---|---|---|
| Usar Vite | Facilita la ejecucion local y soporta modulos ES de forma simple. | Permite recarga rapida y mantiene el proyecto actualizable. | package.json, index.html |
| Usar JSON Server | Queria simular una API REST sin construir un backend completo. | Permite guardar registros y probar consultas con una base local. | src/js/api.js, db.json |
| Usar Bootstrap | Queria una interfaz responsiva sin estilos complejos manuales. | Acelera el diseño y mantiene consistencia visual. | index.html, src/css/styles.css |
| Usar Bootstrap Icons | Necesitaba iconos claros para botones y secciones. | Mejora la usabilidad y hace la pagina mas accesible. | index.html |
| Usar SweetAlert2 | Queria mostrar mensajes mas claros que los alertas nativos. | Facilita la confirmacion de acciones y retroalimentacion al usuario. | src/js/app.js |
| Usar Chart.js | Queria presentar datos de forma visual durante la exposicion. | Hace que los resultados sean faciles de explicar y entender. | src/js/dashboard.js |
| Separar archivos JavaScript | Queria mantener el codigo organizado y modular. | Facilita mantener, probar y actualizar funciones separadas. | src/js/app.js, src/js/api.js, src/js/validaciones.js, src/js/dashboard.js |
| Crear validaciones en formulario | Necesitaba evitar registros con datos incompletos o invalidos. | Mejora la calidad de los datos y evita errores en la interfaz. | src/js/validaciones.js |
| Crear carpeta de evidencias | El proyecto requiere evidencias visibles para la entrega. | Ayuda a organizar capturas y cumplir el script de revision. | Carpetas `evidencias/*` |
| Crear plan de mejora continua | Queria mostrar que el proyecto puede evolucionar despues de la entrega. | Demuestra pensamiento de mejora y prepara una exposicion mas completa. | docs/03-plan-mejora-continua.md |

## Preguntas de apoyo

1. Que problema resolvio esta decision?
   - Cada decision resolvio una necesidad concreta: Vite para ejecutar rapido, JSON Server para simular datos, Bootstrap para interfaz, SweetAlert2 para mejores mensajes y Chart.js para visualizacion.
2. Como mejoro la experiencia del usuario?
   - El usuario ve una interfaz clara, recibe alertas comprensibles y puede inspeccionar datos guardados con el dashboard.
3. Como facilito la organizacion del codigo?
   - Separar responsabilidades en modulos hizo el codigo legible y redujo el riesgo de errores en cambios futuros.
4. Como ayudo a probar o presentar el proyecto?
   - JSON Server y el dashboard facilitan verificar que el registro funciona y tienen datos concretos para la demo.
5. Que pasaria si no hubieras tomado esa decision?
   - Sin estas decisiones el proyecto tendria una interfaz mas dura, menos control de datos y seria mas dificil explicar su funcionamiento en la exposicion.
