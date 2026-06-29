# 07 - Preguntas para defensa del proyecto

Prepara respuestas claras para estas preguntas. Te ayudaran a defender tu proyecto durante la exposicion.

1. Que problema resuelve tu proyecto?
   - Resuelve la necesidad de registrar visitantes interesados en una feria rural digital y gestionar esos datos en una interfaz clara.
2. Para que tipo de usuarios fue pensado?
   - Fue pensado para organizadores de ferias, instructores, estudiantes y comunidades rurales que quieren llevar un control de asistentes.
3. Cual es la funcionalidad mas importante?
   - La funcionalidad mas importante es el registro validado de visitantes y el guardado de esos datos en una API local simulada.
4. Por que usaste Vite?
   - Use Vite porque ofrece un servidor local rapido, soporte de modulos ES y recarga inmediata durante el desarrollo.
5. Por que usaste JSON Server?
   - Use JSON Server para simular una API REST sin necesidad de un backend real y poder guardar registros en `db.json`.
6. Por que usaste Bootstrap?
   - Use Bootstrap para crear una interfaz responsive rapidamente y garantizar que la pagina funcione bien en diferentes tamaños de pantalla.
7. Como validas los datos del formulario?
   - Validamos los datos con JavaScript en `src/js/validaciones.js`, revisando nombre, correo, telefono, interes y comentario antes de enviar.
8. Como sabes que los datos se guardan correctamente?
   - Los datos se guardan en JSON Server y se pueden verificar en `http://localhost:3001/visitantes` y en la tabla de la pagina.
9. Que evidencias demuestran que probaste el proyecto?
   - Capturas de pantalla del sitio funcionando, la consola sin errores, la API de JSON Server, la vista responsive y las pruebas de formulario.
10. Que error fue el mas dificil de corregir?
   - El error mas dificil fue asegurar la estructura completa del proyecto y las carpetas de evidencias para que el script de revision pasara correctamente.
11. Que decision tecnica consideras mas importante?
   - La decision mas importante fue usar JSON Server, porque permitio simular datos reales y mostrar la funcionalidad de registro sin un backend completo.
12. Como organizaste los archivos del proyecto?
   - Organice el codigo en `src/js` por responsabilidad: `api.js`, `app.js`, `dashboard.js`, `ui.js` y `validaciones.js`, y mantuve el contenido y la documentacion en `docs`.
13. Como mejorarias la accesibilidad del sitio?
   - Mejoraria la accesibilidad agregando etiquetas ARIA, mejor contraste de colores, soporte de teclado y mensajes mas claros para lectores de pantalla.
14. Que harias si tuvieras que convertir este proyecto en una aplicacion real?
   - Migraria la API a un backend real, agregaria autenticacion, roles de usuario y persistencia en una base de datos segura.
15. Que aprendiste sobre mejora continua?
   - Aprendi que un proyecto no termina al funcionar; se debe pensar en mejoras, documentarlas y planear evolucion futura para hacerlo mas robusto.
