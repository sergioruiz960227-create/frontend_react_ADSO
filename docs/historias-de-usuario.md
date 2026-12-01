# Historias de usuario del módulo de autenticación y usuarios

Este documento complementa las historias de usuario del proyecto **Tienda Nueva** (HU01 a HU12, Fase 1 – Guía 2).
Esas historias describen funciones del negocio (ventas, inventario, créditos, reportes) y suponen que el usuario ya
inició sesión, pero ninguna describe cómo se registra, cómo ingresa ni cómo se consultan los usuarios. Aquí se agregan
las tres que faltan, con la misma plantilla ágil y la numeración continuada: **HU13**, **HU14** y **HU15**.

## Plantilla de historia de usuario ágil

| ID   | Tipo de usuario | Quiero                                                                                                     | Para que pueda                                                                       |
| ---- | --------------- | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| HU13 | Usuario         | Como usuario quiero registrarme en el sistema con un nombre de usuario y una contraseña                    | para que pueda contar con una cuenta de acceso al sistema                            |
| HU14 | Usuario         | Como usuario quiero iniciar sesión con mi usuario y mi contraseña                                          | para que pueda acceder al sistema de forma segura                                    |
| HU15 | Usuario         | Como usuario con sesión iniciada quiero ver la lista de usuarios registrados, con un resumen y un buscador | para que pueda saber quiénes tienen una cuenta en el sistema y cuándo se registraron |

## Requerimientos funcionales asociados

Continúan la numeración del proyecto (RF01 a RF13).

| ID   | Requerimiento                                                                                                           |
| ---- | ----------------------------------------------------------------------------------------------------------------------- |
| RF14 | El sistema debe permitir registrar usuarios con un nombre de usuario único y una contraseña                             |
| RF15 | El sistema debe validar el usuario y la contraseña antes de permitir el acceso y entregar un token de acceso            |
| RF16 | El sistema debe mostrar, a quien tenga la sesión iniciada, la lista de usuarios registrados con un resumen de sus datos |

## Tabla de trazabilidad

| Historia | Requerimiento | Criterios de aceptación                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Prioridad |
| -------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| HU13     | RF14          | El sistema solicita usuario, contraseña y confirmación de la contraseña.<br>El sistema valida que los campos no estén vacíos y que las dos contraseñas coincidan.<br>El sistema no permite registrar un usuario que ya existe.<br>Al registrar, el sistema confirma el registro y lleva al inicio de sesión.                                                                                                                                                                                                                                                                      | Alta      |
| HU14     | RF15          | El sistema solicita usuario y contraseña.<br>El sistema valida los datos contra los usuarios registrados.<br>Si los datos son correctos, el sistema entrega un token, guarda la sesión y permite el acceso a la pantalla de usuarios.<br>Si son incorrectos, el sistema muestra un mensaje de error y no da acceso.<br>Las pantallas protegidas no se pueden abrir sin una sesión iniciada.                                                                                                                                                                                       | Alta      |
| HU15     | RF16          | La pantalla solo está disponible con la sesión iniciada; sin ella, el sistema lleva al inicio de sesión.<br>El sistema muestra el código, el usuario y la fecha de registro de cada usuario, sin mostrar contraseñas.<br>El sistema muestra cuatro tarjetas: usuarios totales, registrados hoy, registrados en los últimos 7 días y último registro.<br>El sistema permite buscar por nombre de usuario o por código.<br>El sistema marca como "Nuevo" a los usuarios registrados en los últimos 7 días.<br>Si la sesión venció, el sistema lleva al inicio de sesión y lo avisa. | Alta      |

## Relación con los requerimientos no funcionales del proyecto

| Requerimiento                                                                            | Cómo se relaciona con este módulo                                                                                                                                                                                                       |
| ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RNF01. El sistema debe cifrar datos personales y financieros                             | Se cumple para la contraseña: el servicio web la guarda cifrada con bcrypt y nunca en texto plano. La lista de usuarios tampoco la entrega, ni cifrada.                                                                                 |
| RNF03. El sistema debe permitir varios roles de usuario con diferentes niveles de acceso | No se cubre en este módulo: el servicio web solo maneja usuario y contraseña, sin roles. Lo que sí se controla es el acceso: el servicio de usuarios exige un token válido. Los roles hacen parte del sistema completo de Tienda Nueva. |
