# Front-end de Tienda Nueva en React: autenticación y usuarios

Evidencias GA7-220501096-AA4-EV03 (componente front-end) y GA8-220501096-AA1-EV01 (integración de módulos).
Aprendiz: Sergio Andrés Ruiz Sanabria · Programa: Análisis y Desarrollo de Software (SENA).

Aplicación web hecha con **React y Vite** que permite **registrar usuarios, iniciar sesión y consultar los usuarios registrados**. Es el primer módulo de la conversión a React del sistema **Tienda Nueva**: sigue su diseño y se construye con los componentes definidos en la evidencia AA4-EV02.

Consume el servicio web [`prueba_node_ADSO`](https://github.com/sergioruiz960227-create/prueba_node_ADSO) sin mezclarse con el backend del proyecto original.

## Qué se agregó en la segunda evidencia

La primera versión (etiqueta `aa4-ev03`) tenía el registro y el inicio de sesión. Para integrarlo con el backend se agregó:

- La **pantalla de usuarios** con menú lateral, cuatro tarjetas de resumen, buscador y tabla.
- El **token**: el inicio de sesión lo guarda y lo envía al backend para consultar los usuarios.
- Seis componentes nuevos, los cálculos de las tarjetas y **73 pruebas unitarias**.

## Tecnologías

React 19, Vite 8, React Router 7, JavaScript (JSX) y CSS. Pruebas con Vitest y Testing Library. Revisión de código con oxlint y formato con Prettier.

## Requisitos previos

- Node.js 20.19 o superior (o 22.12 o superior).
- MySQL encendido (se usa el de XAMPP).
- El servicio web `prueba_node_ADSO` instalado y en ejecución en el puerto 3000 (su README explica cómo).

## Instalación y ejecución

La aplicación necesita **tres cosas encendidas al mismo tiempo**: la base de datos, el servicio web y el front-end.

**1. Base de datos y servicio web (una sola vez)**

1. Clonar el servicio web: `git clone https://github.com/sergioruiz960227-create/prueba_node_ADSO.git`
2. Seguir las instrucciones de su README: importar el archivo `.sql`, copiar `.env.example` como `.env`, generar la clave `JWT_SECRET` y ejecutar `npm install`.

**2. Encender el servicio web** (en una terminal, dentro de `prueba_node_ADSO`)

```bash
npm start
```

Debe mostrar `Servidor escuchando en http://localhost:3000`.

**3. Encender el front-end** (en otra terminal)

```bash
git clone https://github.com/sergioruiz960227-create/frontend_react_ADSO.git
cd frontend_react_ADSO
npm install
npm run dev
```

Abrir en el navegador la dirección que muestra la terminal (normalmente `http://localhost:5173`). **Se abre el front-end, no el puerto 3000.**

Para entrar hay que registrar un usuario primero (pantalla de registro) y luego iniciar sesión con él.

### Cómo se conectan

El navegador solo habla con el front-end. Vite reenvía toda petición que empiece por `/api` hacia `http://localhost:3000` (configurado en `vite.config.js`). Así se evita el bloqueo CORS del navegador sin modificar el servicio web.

## Scripts disponibles

| Comando                  | Qué hace                                                              |
| ------------------------ | --------------------------------------------------------------------- |
| `npm run dev`            | Inicia el servidor de desarrollo                                      |
| `npm run build`          | Genera la versión de producción en la carpeta `dist`                  |
| `npm run preview`        | Muestra la versión de producción                                      |
| `npm run lint`           | Revisa el código con oxlint                                           |
| `npm run format`         | Da formato a todo el código con Prettier                              |
| `npm run format:check`   | Comprueba el formato sin modificar archivos                           |
| `npm test`               | Ejecuta las pruebas unitarias                                         |
| `npm run test:cobertura` | Ejecuta las pruebas y muestra qué porcentaje del código recorren      |
| `npm run verificar`      | Ejecuta `lint`, `format:check` y `test` juntos (antes de cada commit) |

## Pantallas

| Ruta        | Pantalla            | Acceso                   |
| ----------- | ------------------- | ------------------------ |
| `/login`    | Inicio de sesión    | Público                  |
| `/registro` | Registro de usuario | Público                  |
| `/usuarios` | Usuarios            | Solo con sesión iniciada |

Cualquier otra dirección lleva a `/usuarios`, que a su vez redirige al inicio de sesión si no hay sesión. Al iniciar sesión se llega directamente a la pantalla de usuarios.

### Pantalla de usuarios

- **Menú lateral y encabezado**, con el nombre del usuario y el botón Cerrar Sesión. En pantallas pequeñas el menú se abre con el botón ☰.
- **Cuatro tarjetas** calculadas con los datos reales de la tabla de usuarios del backend: usuarios totales, registrados hoy, registrados en los últimos 7 días y último registro (con su fecha).
- **Buscador** por nombre de usuario o por código.
- **Tabla** con el código, el usuario, la fecha de registro y una etiqueta: "Nuevo" si el usuario se registró en los últimos 7 días y "Registrado" si es más antiguo.
- Si la sesión venció, vuelve al inicio de sesión con el aviso "Sesión expirada". Si el backend no responde, muestra un mensaje de error y las tarjetas sin datos.

## Servicios del backend que consume

| Método | Ruta            | Uso en el front-end                                           |
| ------ | --------------- | ------------------------------------------------------------- |
| POST   | `/api/register` | Registro de usuario                                           |
| POST   | `/api/login`    | Inicio de sesión: entrega el token y los datos del usuario    |
| GET    | `/api/usuarios` | Lista de usuarios (exige el token en `Authorization: Bearer`) |

Todas las llamadas están concentradas en `src/servicios/`. El detalle de cada servicio, sus códigos y sus mensajes está en el README del backend.

## Estructura del proyecto

```
index.html                         Página base (carga la fuente Poppins y el script principal)
vite.config.js                     Configuración de Vite y proxy hacia el servicio web
vitest.config.js                   Configuración de las pruebas
.prettierrc / .prettierignore      Reglas de formato
.oxlintrc.json                     Reglas de revisión de código
docs/                              Artefactos: historias de usuario, casos de uso y trazabilidad
src/
  main.jsx                         Punto de entrada: monta la aplicación y el enrutador
  App.jsx                          Define las rutas
  index.css                        Estilos (paleta y diseño de Tienda Nueva)
  componentes/                     Piezas reutilizables de la interfaz
  paginas/                         Pantallas completas
  servicios/                       Comunicación con el backend y manejo de la sesión
  utilidades/                      Cálculos de las tarjetas y formato de fechas
  pruebas/                         Configuración de las pruebas y servidor falso
```

Las pruebas de cada módulo están junto al código que prueban (archivos `.test.js` y `.test.jsx`).

## Componentes

| Componente           | Función                                                                         |
| -------------------- | ------------------------------------------------------------------------------- |
| `FormularioLogin`    | Formulario de inicio de sesión con validación; guarda la sesión con el token    |
| `FormularioRegistro` | Formulario de registro, con confirmación de la contraseña                       |
| `CampoFormulario`    | Etiqueta con su campo de entrada, reutilizada en los formularios                |
| `Mensaje`            | Cuadro de error o de éxito                                                      |
| `RutaProtegida`      | Redirige al inicio de sesión si no hay sesión iniciada                          |
| `DisenoPrincipal`    | Junta el menú lateral, el encabezado y el contenido de las pantallas con sesión |
| `Sidebar`            | Menú lateral, con versión para pantallas pequeñas                               |
| `Encabezado`         | Título de la pantalla, usuario con sesión iniciada y botón Cerrar Sesión        |
| `TarjetaResumen`     | Tarjeta con un dato resumido                                                    |
| `BarraBusqueda`      | Buscador que avisa a la pantalla con cada cambio                                |
| `TablaDatos`         | Tabla reutilizable: recibe columnas y filas                                     |
| `Badge`              | Etiqueta de color para un estado                                                |

De los nueve componentes definidos en la evidencia AA4-EV02, ocho están codificados: `Sidebar`, `Encabezado`, `TarjetaResumen`, `TablaDatos`, `BarraBusqueda`, `Badge`, `FormularioRegistro` y `RutaProtegida`. Falta `Modal`, que se necesitará cuando se agreguen las acciones de editar y eliminar. `FormularioLogin`, `CampoFormulario`, `Mensaje` y `DisenoPrincipal` se agregaron al codificar.

## Seguridad en el front-end

- El inicio de sesión recibe un token del backend y lo guarda en `sessionStorage` junto con el nombre del usuario. Se borra al cerrar sesión o al cerrar la pestaña.
- El token se envía solo al servicio de usuarios, en el encabezado `Authorization: Bearer`.
- Si el backend responde 401 (token vencido o alterado), la aplicación borra la sesión y lleva al inicio de sesión.
- `RutaProtegida` impide abrir las pantallas privadas sin sesión. La validación definitiva siempre la hace el backend: sin un token válido no entrega la lista de usuarios.
- La contraseña nunca se guarda en el navegador, y el backend nunca la envía.

## Estándares de codificación

- **Formato:** Prettier con 4 espacios, comillas simples, punto y coma, sin comas finales y líneas de hasta 120 caracteres (`.prettierrc`).
- **Revisión de código:** oxlint con reglas que exigen `===`, `let`/`const` en lugar de `var`, no dejar variables sin usar y avisar de `console.log` olvidados (`.oxlintrc.json`).
- **Nombres:** componentes y archivos de componentes en `PascalCase` (`FormularioLogin.jsx`); funciones, variables y archivos de servicios en `camelCase` y en español (`iniciarSesion`, `authServicio.js`); constantes en `MAYUSCULAS_CON_GUION_BAJO` (`CLAVE_SESION`).
- **Comentarios:** cada archivo empieza con un comentario que explica su propósito, y las funciones con lógica llevan su propio comentario, en español.
- **Comprobación:** antes de cada commit se ejecuta `npm run verificar`.

## Pruebas unitarias

```bash
npm test
```

Son **73 pruebas** en 5 archivos. No necesitan el backend ni la base de datos: usan un servidor falso (`src/pruebas/servidorFalso.js`) que imita las respuestas reales del servicio web, por eso funcionan en cualquier equipo.

| Archivo                                  | Pruebas | Qué revisa                                                                                                          |
| ---------------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------- |
| `src/utilidades/resumenUsuarios.test.js` | 9       | Los cálculos de las tarjetas, los casos límite (lista vacía, empates, 7 días exactos) y el formato de fechas        |
| `src/servicios/sesionServicio.test.js`   | 6       | Guardar y leer la sesión, sesión sin token, datos dañados y almacenamiento que falla                                |
| `src/servicios/servicios.test.js`        | 12      | El cliente HTTP, el registro, el inicio de sesión y la lista de usuarios con token, token vencido y backend apagado |
| `src/componentes/componentes.test.jsx`   | 21      | Cada componente por separado                                                                                        |
| `src/paginas/paginas.test.jsx`           | 25      | Las pantallas completas: inicio de sesión, registro, usuarios y rutas                                               |

Con `npm run test:cobertura` se obtiene el informe de cobertura: las pruebas recorren el 100 % de las líneas del código del front-end.

## Pruebas manuales

Con la base de datos, el servicio web y el front-end encendidos:

| Caso                                  | Pasos                                                          | Resultado esperado                                                                        |
| ------------------------------------- | -------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Acceso sin sesión                     | Abrir `/usuarios` sin haber iniciado sesión                    | Redirige al inicio de sesión                                                              |
| Inicio de sesión con campos vacíos    | Pulsar Iniciar Sesión sin escribir nada                        | Error: "Usuario y contraseña son obligatorios"                                            |
| Registro con contraseñas distintas    | Escribir una confirmación diferente y pulsar Registrar Usuario | Error: "Las contraseñas no coinciden"                                                     |
| Registro correcto                     | Registrar un usuario nuevo                                     | Lleva al inicio de sesión con el aviso "Registro exitoso"                                 |
| Registro de un usuario existente      | Registrar de nuevo el mismo usuario                            | Error: "El usuario ya existe"                                                             |
| Inicio de sesión con clave incorrecta | Escribir un usuario válido con otra contraseña                 | Error: "Error en la autenticación"                                                        |
| Inicio de sesión correcto             | Escribir usuario y contraseña correctos                        | Muestra la pantalla de usuarios con las tarjetas y la tabla                               |
| Datos de las tarjetas                 | Comparar las tarjetas con la tabla                             | "Usuarios totales" coincide con las filas y "Último registro" con el usuario más reciente |
| Búsqueda                              | Escribir parte de un nombre en el buscador                     | La tabla se filtra y el pie indica "Mostrando X de Y usuarios"                            |
| Usuario nuevo                         | Registrar un usuario e iniciar sesión con él                   | Aparece con la etiqueta "Nuevo" y las tarjetas aumentan                                   |
| Menú en pantalla pequeña              | Reducir el ancho de la ventana y pulsar ☰                     | El menú lateral se abre y se cierra al tocar el fondo                                     |
| Cierre de sesión                      | Pulsar Cerrar Sesión y abrir `/usuarios`                       | Vuelve al inicio de sesión y `/usuarios` queda protegida                                  |
| Servicio web apagado                  | Apagar el servicio web y abrir `/usuarios` con sesión          | Error: "No se pudo cargar la lista de usuarios" y las tarjetas sin datos                  |

## Versionamiento

El proyecto se desarrolló con Git y se publicó en GitHub. Los commits siguen el estilo de mensajes convencionales (`feat:`, `docs:`, `test:`, `style:`, `chore:`). La etiqueta `aa4-ev03` marca el estado entregado en la evidencia anterior.

## Artefactos

Este módulo parte de los artefactos elaborados para Tienda Nueva y agrega los que le faltaban:

- [Historias de usuario](docs/historias-de-usuario.md)
- [Casos de uso](docs/casos-de-uso.md), con sus diagramas
- [Trazabilidad de artefactos](docs/trazabilidad-artefactos.md): de cada artefacto al código, diferencias con el prototipo y pantallas del prototipo

## Alcance y limitaciones

- La pantalla de usuarios es de **solo lectura**: no se pueden editar ni eliminar usuarios.
- Solo se manejan **usuario y contraseña**, que es lo que soporta el servicio web. Los campos adicionales del prototipo (nombres, correo, rol) y la recuperación de contraseña corresponden al sistema completo de Tienda Nueva. Detalle en la [trazabilidad](docs/trazabilidad-artefactos.md#3-alcance-y-diferencias-con-el-prototipo).
- No hay roles: todos los usuarios ven la misma pantalla.
- El token se guarda en `sessionStorage`; en una aplicación de producción convendría un almacenamiento más protegido.
- El menú lateral solo tiene la opción Usuarios; crecerá con los demás módulos de Tienda Nueva a medida que se conviertan a React.
