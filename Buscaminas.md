# Descripción del Proyecto

La aplicación Buscaminas es una aplicación web que permite a los usuarios jugar al clásico juego de Buscaminas. La aplicación gestiona tanto las partidas activas como el histórico de las partidas jugadas, incluyendo las partidas ganadas y perdidas. Además, la aplicación incluye un sistema de gestión de usuarios con dos roles principales: administrador y jugador.

## Roles

### Administrador

El administrador tiene la capacidad de gestionar los usuarios de la aplicación. Sus funciones incluyen:

- Alta, baja, modificación, activación y acceso de usuarios.
- Listar usuarios.
- Buscar un usuario concreto.
- Registrar, modificar y eliminar usuarios.
- Cambiar la contraseña de un usuario específico.

El administrador también puede acceder a la aplicación como un jugador normal.

### Jugador

Los jugadores pueden realizar las siguientes acciones en la aplicación:

- Crear partidas personalizadas o partidas estándar.
- Jugar, indicando qué casilla quieren destapar.
- Solicitar el rendimiento en una partida, lo que resultará en la partida cerrada y considerada como perdida.
- Solicitar un cambio de contraseña proporcionando su correo electrónico.
- Obtener un ranking de jugadores, que muestra una lista de usuarios ordenada de mayor a menor cantidad de partidas ganadas.


### Base de Datos

El SQL de la base de datos esta en la carpeta BBDD


### Documentación

El archivo README.md en el repositorio contiene un resumen del uso de la API, incluyendo ejemplos de uso del servicio.


#### Acceso a la Base de Datos

A través de la clase ConexionBD en la carpeta conexión


#### Clase Constantes

La clase Constantes esta en el .gitignore para proteger datos sensibles.



### Estructura de Clases en PHP

- **BBDD:** Carpeta que contiene la base de datos.
- **Conexion:** Carpeta que contiene la clase ConexionBD.
- **Error:** Carpeta que contiene la clase Error.
- **Model:** Carpeta que contiene las clases FactoriaBuscaminas, MalPartida y User.
- **Utils:** Carpeta que contiene la clase Constantes y Controller.
- **index.php:** Archivo principal de rutas.
