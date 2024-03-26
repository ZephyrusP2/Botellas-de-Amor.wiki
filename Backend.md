## Diagrama de Arquitectura

![BdA_DA drawio](https://github.com/ZephyrusP2/Botellas-de-Amor/assets/85181687/9b202ffd-8a19-46fb-8ed9-18ead2182d1f)

## Endpoints

### Registro del Usuario

**Endpoint:** `api/accounts/user/register`

Esta ruta se encarga de gestionar todo el proceso de inicio de sesión. Se deben enviar los siguientes datos mediante un objeto JSON:

- `name`: Nombre del usuario.
- `last_name`: Apellido del usuario.
- `birth_date`: Fecha de nacimiento del usuario (es con el formato YYYY/MM/DD).
- `gender`: Género del usuario.
- `email`: Correo electrónico del usuario.
- `password`: Contraseña del usuario.

La respuesta de esta ruta es un token, el cual se asigna al usuario y le permite llevar a cabo acciones en la plataforma.

### Inicio de sesión del Usuario

**Endpoint:** `api/accounts/user/login`

Esta ruta se encarga de gestionar todo el proceso de inicio de sesión. Se deben enviar los siguientes datos mediante un objeto JSON:

- `email`: Correo electrónico del usuario.
- `password`: Contraseña del usuario.

La respuesta de esta ruta es un token, el cual se asigna al usuario y le permite llevar a cabo acciones en la plataforma.

### Inicio de sesión del Administrador

**Endpoint:** `api/accounts/admin/login`

Esta ruta se encarga de gestionar todo el proceso de inicio de sesión. Se deben enviar los siguientes datos mediante un objeto JSON:

- `email`: Correo electrónico del administrador.
- `password`: Contraseña del administrador.

La respuesta de esta ruta es un token, el cual se asigna al administrador y le permite llevar a cabo acciones en la plataforma.

### Inicio de sesión del Operador

**Endpoint:** `api/accounts/operator/login`

Esta ruta se encarga de gestionar todo el proceso de inicio de sesión. Se deben enviar los siguientes datos mediante un objeto JSON:

- `email`: Correo electrónico del operador.
- `password`: Contraseña del operador.

La respuesta de esta ruta es un token, el cual se asigna al operador y le permite llevar a cabo acciones en la plataforma.

### CRUD del Usuario

**Endpoint:** `api/accounts/user/<id>`

Esta ruta se encarga de gestionar todo el proceso de CRUD de un usuario en específico, solo pueden modificarlo los usuarios que tengan como `role` admin y el propio usuario. Hay tres maneras de usarlo:

- `GET`: Trae toda la información del usuario.
- `PUT`: Cambia toda la información del usuario (se debe enviar todos los campos en el objeto JSON).
- `PATCH`: Cambia solo los campos enviados en el objeto JSON.

La respuesta de esta ruta es un objeto JSON con la información del usuario.

### Listar los Usuarios

**Endpoint:** `api/accounts/user/all`

Esta ruta se encarga de listar todos los usuarios guardados en el sistema. Solo pueden acceder a ella los usuarios que tengan asignado el rol de `admin`. El modo de uso es el siguiente:

- **GET:** Trae toda la información de los usuarios.

La respuesta de esta ruta es un objeto JSON con objetos JSON que contienen la información de cada usuario.