# PICPE - Prueba Integral de Competencias para Practicantes Empresariales

Aplicacion web de una sola pagina (`index.html`) para Universidad CESMAG, Practica Empresarial Externa.

- **Estudiantes:** responden la prueba y solo pueden crear su propio registro; no ven puntajes, no pueden leer, modificar ni borrar la base.
- **Docente:** Acceso docente con contrasena. Panel con dashboard, ranking de los 10 mejores puntajes, tabla, detalle, correo de retroalimentacion y exportacion a CSV.
- **Base de datos:** Firebase Realtime Database (`unicesmag-picpe`). La lectura exige iniciar sesion con el usuario docente (Authentication, Correo/Contrasena: `docente@picpe-unicesmag.app`, misma contrasena del panel).

## Reglas de seguridad
Publicar el contenido de `firebase-rules.json` en Firebase Console, Realtime Database, Reglas.

## Recuperar datos
`PICPE_Recuperacion_Datos.html` lee la base (pide la contrasena docente) y exporta CSV y JSON.
