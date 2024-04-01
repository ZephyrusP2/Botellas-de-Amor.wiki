# Diagrama de Arquitectura

<p align="center">
  <img src="https://github.com/ZephyrusP2/Botellas-de-Amor/assets/85181687/f844a669-3a8f-40ee-9e92-dc0922a6464a" alt="Diagrama de arquitectura">
</p>

# Diagrama de Clases

<p align="center">
  <img src="https://github.com/ZephyrusP2/Botellas-de-Amor/assets/85181687/fa3ab0fb-8129-4bf3-b9f3-3ffcf2b8dfa9" alt="Diagrama de clases">
</p>

# Endpoints

## Usuario

### Registro del Usuario

**Endpoint:** `api/accounts/user/register`

Esta ruta se encarga de gestionar todo el proceso del registro. Se deben enviar los siguientes datos mediante un objeto JSON:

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

### Inicio de sesión de la página de administrador

**Endpoint:** `api/accounts/admin/login`

Esta ruta se encarga de gestionar todo el proceso de inicio de sesión. Se deben enviar los siguientes datos mediante un objeto JSON:

- `email`: Correo electrónico del administrador u operador.
- `password`: Contraseña del administrador u operador.

La respuesta de esta ruta es un token, el cual se asigna al administrador u operador y le permite llevar a cabo acciones en la plataforma. Y el role que este tiene, que es `admin` u `operator`.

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

## Puntos de acopio

### Create del punto de acopio

**Endpoint:** `api/disposal/site/create`

Esta ruta se encarga de crear los puntos de acopio. Solo pueden acceder a ella los usuarios que tengan asignado el rol de `admin`. Se deben enviar los siguientes datos mediante el método `POST`:

- `image`: Path donde se encuentra la imagen.
- `opens`: Hora de apertura. El dato se manda de la siguiente manera `HH:MM:SS` ej. `10:00:00`.
- `closes`: Hora de cierre. El dato se manda de la siguiente manera `HH:MM:SS` ej. `17:00:00`.
- `name`: Nombre del punto de acopio.
- `address`: La dirección del punto de acopio.

### Retreive del punto de acopio

**Endpoint:** `api/disposal/site/show/<id>`

Esta ruta se encarga de devolver un puntos de acopio en específico. Solo pueden acceder a ella los usuarios que tengan asignado el rol de `admin`. Se debe acceder por el método `GET`.

### Update del punto de acopio

**Endpoint:** `api/disposal/site/update/<id>`

Esta ruta se encarga de editar un puntos de acopio en específico. Solo pueden acceder a ella los usuarios que tengan asignado el rol de `admin`. Se debe acceder por el método `PUT`.

### Delete del punto de acopio

**Endpoint:** `api/disposal/site/delete/<id>`

Esta ruta se encarga de editar un puntos de acopio en específico. Solo pueden acceder a ella los usuarios que tengan asignado el rol de `admin`. Se debe acceder por el método `DELETE`.

### Listar los puntos de acopio

**Endpoint:** `api/disposal/site/list`

Esta ruta se encarga de devolver todos los puntos de acopio guardados en la base de datos. Solo pueden acceder a ella los usuarios que tengan asignado el rol de `admin`. Se debe acceder por el método `GET`.

## Retos

### Create del reto

**Endpoint:** `api/disposal/challenge/create`

Esta ruta se encarga de crear los retos. Solo pueden acceder a ella los usuarios que tengan asignado el rol de `admin`. Se deben enviar los siguientes datos mediante el método `POST`:

- `challenge`: El nombre del reto que se va a crear.
- `experience`: La cantidad de experiencia que gana el usuario con dicho reto.

### Retreive del reto

**Endpoint:** `api/disposal/challenge/show/<id>`

Esta ruta se encarga de devolver un reto en específico. Solo pueden acceder a ella los usuarios que tengan asignado el rol de `admin`. Se debe acceder por el método `GET`.

### Update del reto

**Endpoint:** `api/disposal/challenge/update/<id>`

Esta ruta se encarga de editar un reto en específico. Solo pueden acceder a ella los usuarios que tengan asignado el rol de `admin`. Se debe acceder por el método `PUT`.

### Delete del reto

**Endpoint:** `api/disposal/challenge/delete/<id>`

Esta ruta se encarga de eliminar un reto en específico. Solo pueden acceder a ella los usuarios que tengan asignado el rol de `admin`. Se debe acceder por el método `DELETE`.

### Listar los retos

**Endpoint:** `api/disposal/challenge/list`

Esta ruta se encarga de devolver todos los retos guardados en la base de datos. Solo pueden acceder a ella los usuarios que tengan asignado el rol de `admin`. Se debe acceder por el método `GET`.

## Facts (Hechos interesantes)

### Create del hecho

**Endpoint:** `api/disposal/fact/create`

Esta ruta se encarga de crear los hechos. Solo pueden acceder a ella los usuarios que tengan asignado el rol de `admin`. Se deben enviar los siguientes datos mediante el método `POST`:

- `message`: La explicación del hecho.

### Retreive del hecho

**Endpoint:** `api/disposal/fact/show/<id>`

Esta ruta se encarga de devolver un hecho en específico. Solo pueden acceder a ella los usuarios que tengan asignado el rol de `admin`. Se debe acceder por el método `GET`.

### Update del hecho

**Endpoint:** `api/disposal/fact/update/<id>`

Esta ruta se encarga de editar un hecho en específico. Solo pueden acceder a ella los usuarios que tengan asignado el rol de `admin`. Se debe acceder por el método `PUT`.

### Delete del hecho

**Endpoint:** `api/disposal/fact/delete/<id>`

Esta ruta se encarga de eliminar un hecho en específico. Solo pueden acceder a ella los usuarios que tengan asignado el rol de `admin`. Se debe acceder por el método `DELETE`.

### Listar los hechos

**Endpoint:** `api/disposal/fact/list`

Esta ruta se encarga de devolver todos los hechos guardados en la base de datos. Solo pueden acceder a ella los usuarios que tengan asignado el rol de `admin`. Se debe acceder por el método `GET`.