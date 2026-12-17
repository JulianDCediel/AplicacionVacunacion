# Aplicación de vacunación, Secretaría de Salud

Aplicación de escritorio en Java para llevar el registro de una jornada de vacunación, hecha como proyecto de la universidad. Guarda los pacientes, el personal que vacuna, los lotes de vacunas y cada dosis aplicada, y genera los informes en PDF.

## Qué hace

Al entrar se inicia sesión y, según el cargo del usuario (personal médico o administrativo), se abre un menú distinto. Desde ahí se registran y modifican pacientes y empleados, se buscan por documento, se registran los pedidos y lotes de vacunas (con su laboratorio) y se anota cada vacunación con el paciente, el lote y la dosis.

La aplicación genera cuatro informes en PDF, que son el de empleados, el de pacientes, el de vacunas y el general de dosis aplicadas. En la raíz del repositorio están ejemplos de cada uno (`InformeEmpleados.pdf`, `InformePacientes.pdf`, `InformeLotes.pdf` e `InformeVacunacion.pdf`).

## Tecnologías

| Parte | Herramientas |
|---|---|
| Lenguaje | Java 17 |
| Interfaz | Swing (ventanas diseñadas con el editor de NetBeans) |
| Base de datos | MySQL, con el conector JDBC 5.1 incluido en `driver-connector/` |
| Informes | iText 5, incluido en `Driver-PDF/` |
| Arquitectura | MVC, con clases DAO para el acceso a datos |

## Estructura

```
src/SecretariaSalud/Main.java   punto de entrada
src/vistas_proyecto/            ventanas (login, menús, registros, búsquedas e informes)
src/Controlador/                controladores de cada ventana
src/Modelo/                     conexión a MySQL y clases DAO (pacientes, trabajadores, lotes, vacunación)
basededatos.sql                 script de la base de datos secsalud
```

## Cómo ejecutarlo

1. Crea la base de datos en MySQL ejecutando `basededatos.sql`, que crea el esquema `secsalud` con sus tablas.
2. Abre `src/Modelo/Conexion.java` y pon el usuario y la contraseña de tu MySQL local.
3. Abre el proyecto en NetBeans (con JDK 17), revisa que en las librerías del proyecto estén los dos .jar de `driver-connector/` y `Driver-PDF/`, y ejecútalo. La clase principal es `SecretariaSalud.Main`.

## Autor

Julián Cediel, Tecnólogo en Sistematización de Datos de la Universidad Distrital Francisco José de Caldas. [LinkedIn](https://www.linkedin.com/in/julianced/)
