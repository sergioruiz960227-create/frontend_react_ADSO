# Trazabilidad de artefactos

Este módulo es la **autenticación y la consulta de usuarios de Tienda Nueva**, construidos con React sobre el servicio
web `prueba_node_ADSO` (registro, inicio de sesión con token y lista de usuarios protegida). Su codificación parte de
los artefactos que ya se habían elaborado para el proyecto. Este documento muestra de dónde sale cada decisión y en
qué parte del código quedó.

## 1. Artefactos de referencia del proyecto

| Artefacto                  | Documento del proyecto                                        | Qué aporta a este módulo                                                                                            |
| -------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Requerimientos             | Requerimientos funcionales y no funcionales (Fase 1 – Guía 2) | RNF01 (cifrar datos) y RNF03 (roles de usuario). Se agregaron RF14, RF15 y RF16.                                    |
| Historias de usuario       | Historias de usuario (Fase 1 – Guía 2)                        | HU01 a HU12 son de negocio. Se agregaron HU13, HU14 y HU15: ver [historias-de-usuario.md](historias-de-usuario.md). |
| Casos de uso               | Casos de uso (Fase 1 – Guía 2)                                | CU01 a CU13 exigen "usuario autenticado". Se agregaron CU14, CU15 y CU16: ver [casos-de-uso.md](casos-de-uso.md).   |
| Diagrama de clases         | Diagrama de clases (Fase 2 – Guía 4)                          | Clase `Usuario` (idUsuario, nombre, correo, contraseña, rol, estado).                                               |
| Modelo conceptual y lógico | Modelo conceptual y lógico del proyecto (Fase 2 – Guía 4)     | Tabla de usuarios (id_usuario, nombre, correo, contraseña, rol).                                                    |
| Mapa de navegación         | Interfaz gráfica y mapa de navegación (Fase 2 – Guía 5)       | La navegación inicia en el inicio de sesión y, al validar, lleva a la pantalla principal.                           |
| Prototipo                  | Prototipo con navegación en Figma (Fase 3 – Guía 6)           | Pantallas de registro, inicio de sesión y error de inicio de sesión.                                                |
| Pantalla de usuarios       | Módulo Usuarios del front-end de Tienda Nueva                 | Distribución de la pantalla: menú lateral, cuatro tarjetas de resumen, buscador y tabla.                            |
| Componentes front-end      | Documento AA4-EV02                                            | Los componentes que se codifican: ocho de los nueve ya están en el código.                                          |

## 2. Del artefacto al código

El código del front-end está en el repositorio `frontend_react_ADSO`; el servicio web, en `prueba_node_ADSO`.

| Artefacto                                        | Dónde quedó implementado                                                                                                                                                                                                                                                                      |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HU13, RF14, CU14 (registrar usuario)             | Front-end: [`FormularioRegistro.jsx`](../src/componentes/FormularioRegistro.jsx) y `registrarUsuario` en [`authServicio.js`](../src/servicios/authServicio.js). Servicio web: `POST /api/register`.                                                                                           |
| HU14, RF15, CU15 (iniciar sesión)                | Front-end: [`FormularioLogin.jsx`](../src/componentes/FormularioLogin.jsx), `iniciarSesion` en [`authServicio.js`](../src/servicios/authServicio.js) y [`sesionServicio.js`](../src/servicios/sesionServicio.js), que guarda el token. Servicio web: `POST /api/login`, que entrega el token. |
| HU15, RF16, CU16 (consultar usuarios)            | Front-end: [`PaginaUsuarios.jsx`](../src/paginas/PaginaUsuarios.jsx), [`usuariosServicio.js`](../src/servicios/usuariosServicio.js) y los cálculos de las tarjetas en [`resumenUsuarios.js`](../src/utilidades/resumenUsuarios.js). Servicio web: `GET /api/usuarios`.                        |
| Prototipo: Registro de usuario                   | Ruta `/registro`: [`PaginaRegistro.jsx`](../src/paginas/PaginaRegistro.jsx).                                                                                                                                                                                                                  |
| Prototipo: Inicio de sesión                      | Ruta `/login`: [`PaginaLogin.jsx`](../src/paginas/PaginaLogin.jsx).                                                                                                                                                                                                                           |
| Prototipo: Error de inicio de sesión             | Cuadro de error del componente [`Mensaje.jsx`](../src/componentes/Mensaje.jsx), dentro del mismo formulario.                                                                                                                                                                                  |
| Mapa de navegación: pantalla principal           | Ruta `/usuarios`: [`PaginaUsuarios.jsx`](../src/paginas/PaginaUsuarios.jsx), dentro de [`DisenoPrincipal.jsx`](../src/componentes/DisenoPrincipal.jsx) con [`Sidebar.jsx`](../src/componentes/Sidebar.jsx) y [`Encabezado.jsx`](../src/componentes/Encabezado.jsx).                           |
| Pantalla de usuarios de Tienda Nueva             | [`TarjetaResumen.jsx`](../src/componentes/TarjetaResumen.jsx), [`BarraBusqueda.jsx`](../src/componentes/BarraBusqueda.jsx), [`TablaDatos.jsx`](../src/componentes/TablaDatos.jsx) y [`Badge.jsx`](../src/componentes/Badge.jsx).                                                              |
| Precondición "usuario autenticado" (CU01 a CU13) | [`RutaProtegida.jsx`](../src/componentes/RutaProtegida.jsx): sin sesión, redirige al inicio de sesión. En el servicio web, el middleware `verificarToken` exige el token.                                                                                                                     |
| RNF01 (cifrado)                                  | El servicio web guarda la contraseña cifrada con bcrypt y nunca la entrega, ni en la lista de usuarios.                                                                                                                                                                                       |
| Clase `Usuario` y modelo lógico                  | Tabla `usuarios` del servicio web (id, usuario, contraseña cifrada, fecha de registro).                                                                                                                                                                                                       |

## 3. Alcance y diferencias con el prototipo

Para no modificar más de lo necesario el servicio web, este módulo implementa **solo lo que ese servicio soporta**: usuario, contraseña, token y lista de usuarios con su fecha de registro. Las diferencias con el prototipo y con la pantalla de usuarios de Tienda Nueva son estas:

| En Tienda Nueva                                                             | En este módulo                                                                                     | Motivo                                                                                                                                                       |
| --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Registro con nombres, apellidos, cédula, fecha de nacimiento, correo y rol  | Solo usuario, contraseña y confirmación de la contraseña                                           | El servicio web guarda únicamente usuario y contraseña. Los demás campos pertenecen al módulo completo de usuarios del sistema.                              |
| Enlace "¿Olvidó su contraseña?"                                             | No se incluye                                                                                      | El servicio web no tiene recuperación de contraseña.                                                                                                         |
| Roles y permisos por rol (RNF03)                                            | No se incluyen                                                                                     | El servicio web no maneja roles.                                                                                                                             |
| Pantalla separada de error de inicio de sesión                              | Cuadro de error dentro del mismo formulario                                                        | Es la solución que ya usa el inicio de sesión implementado en Tienda Nueva.                                                                                  |
| Tabla de usuarios con teléfono, rol, estado y acciones de editar y eliminar | Tabla de solo lectura con código, usuario, fecha de registro y la etiqueta "Nuevo" o "Registrado"  | El servicio web guarda usuario, contraseña y fecha de registro. Editar y eliminar quedan para una siguiente iteración, que necesitará el componente `Modal`. |
| Tarjetas de usuarios totales, administradores, vendedores e inactivos       | Tarjetas de usuarios totales, registrados hoy, registrados en los últimos 7 días y último registro | No hay roles ni estados: las tarjetas se calculan con lo que sí guarda la tabla, incluida la fecha de registro.                                              |
| Otros módulos en el menú lateral (ventas, inventario, créditos...)          | El menú solo tiene la opción Usuarios                                                              | Los demás módulos se convertirán a React en etapas siguientes.                                                                                               |
| Dashboard principal tras iniciar sesión                                     | La pantalla de usuarios                                                                            | Es el módulo que se integra en esta etapa.                                                                                                                   |

### Seguridad de la sesión

| Aspecto             | En este módulo                                                                                                                                        |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Validación          | El servicio web firma un token al iniciar sesión y lo exige para entregar la lista de usuarios. Un token alterado o vencido recibe una respuesta 401. |
| Almacenamiento      | El token se guarda en `sessionStorage`: se borra al cerrar sesión o al cerrar la pestaña.                                                             |
| Cierre de sesión    | Se elimina el token del navegador, pero el servicio web no lo revoca: sigue siendo válido hasta que venza (8 horas).                                  |
| Rutas del front-end | `RutaProtegida` evita abrir pantallas privadas sin sesión. La validación definitiva la hace siempre el servicio web.                                  |

El aspecto visual (colores, fuente, tarjeta y mensajes) sigue el front-end de Tienda Nueva ya implementado.

## 4. Prototipo de referencia

**Registro de usuario**

![Prototipo: Registro de usuario](img/prototipo-registro.png)

**Inicio de sesión**

![Prototipo: Inicio de sesión](img/prototipo-login.png)

**Error de inicio de sesión**

![Prototipo: Error de inicio de sesión](img/prototipo-error-login.png)
