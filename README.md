# PICPE - Prueba Integral de Competencias para Practicantes Empresariales

Aplicacion web de una sola pagina (`index.html`) para Universidad CESMAG, Practica Empresarial Externa.

- **Estudiantes:** responden la prueba y solo pueden crear su propio registro; no ven puntajes, no pueden leer, modificar ni borrar la base.
- **Docente:** Acceso docente con contrasena. Tres vistas: **Dashboard general** (perfil de competencias del grupo, distribucion de puntajes, matriz de decision tecnica/comportamental, matriz por evaluado, ranking y banderas rojas), **Perfil individual** (radar del evaluado contra el promedio del grupo, competencia por seccion, ubicacion en el grupo y lectura para la decision) y **Tabla de resultados**.
- **Gestionar registros:** seleccion por evaluado o borrado total, con respaldo automatico en JSON y CSV antes de borrar. El borrado alcanza la nube y el dispositivo.
- **Diagnostico de la nube:** informe del estado del SDK, la sesion docente y la lectura, con el codigo de error de Firebase cuando falla.
- **Base de datos:** Firebase Realtime Database (`unicesmag-picpe`). La lectura exige iniciar sesion con el usuario docente (Authentication, Correo/Contrasena: `docente@picpe-unicesmag.app`, misma contrasena del panel).

## Reglas de seguridad
Publicar el contenido de `firebase-rules.json` en Firebase Console, Realtime Database, Reglas.
Los estudiantes solo pueden **crear** su propio registro: no pueden leer, sobrescribir ni borrar.
La lectura y el borrado exigen la sesion de la cuenta docente.

## Clave de sesion y control de pantalla
Desde el panel, boton **Clave de sesion**: genera una clave aleatoria de 6 caracteres
que el docente proyecta en el salon. En la nube solo se guarda su hash SHA-256.
En el mismo cuadro se activa el **control de pantalla**: la prueba se abre en pantalla
completa, cada salida (cambio de pestana, de aplicacion o de pantalla completa) queda
registrada en el resultado, y a la N-esima salida la prueba se cierra y se envia.

Un navegador no puede impedir que se abran otras paginas: esto detecta, avisa y
registra. Para bloqueo real del equipo se requiere Safe Exam Browser o similar.

## Cuenta docente
Si el usuario `docente@picpe-unicesmag.app` no existe en Authentication, la aplicacion lo crea
al primer ingreso con la contrasena del panel. Si existe con otra contrasena, eliminelo en
Firebase Console (Authentication, Users) y vuelva a ingresar.

## Recuperar datos
`PICPE_Recuperacion_Datos.html` lee la base (pide la contrasena docente) y exporta CSV y JSON.
