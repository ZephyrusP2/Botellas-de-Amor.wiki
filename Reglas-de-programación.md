# Reglas de Programación

## Reglas para el Repositorio

### Reglas Generales

**IMPORTANTE:** No se permitirán commits directos en la rama principal (main) para garantizar la revisión previa de cada cambio.

### Reglas para los Commits

Los commits deben seguir la siguiente estructura en inglés: `[Acción] [Descripción]`, por ejemplo, `Add user login form` o `Fix user view not working`. Además, cada commit debe tener una descripción detallada de los cambios realizados.

<p align="center">
  <img src="https://github.com/ZephyrusP2/Botellas-de-Amor/assets/85181687/4cf12170-f9f9-486f-a163-63c1ee3414e7" />
</p>

Se utilizarán los siguientes verbos para describir la acción:

- **Add:** Para agregar código o archivos nuevos. Ejemplo: `Add projects form` o `Add .gitignore`.
- **Implement:** Para introducir nuevas funcionalidades. Ejemplo: `Implement user CRUD`.
- **Fix:** Para corregir problemas. Ejemplo: `Fix api values` o `Fix button color`.
- **Delete:** Para eliminar archivos o código. Ejemplo: `Delete search projects function`.

### Reglas para las Ramas

Cada *issue* debe tener asignada una rama con el formato `[Tipo]/[Descripción]`, como por ejemplo, `feature/admin-crud` o `task/edit-project`.

Los tipos de ramas son:

- **feature:** Asociada a una historia de usuario. Ejemplo: `feature/agendar-recoleccion`.
- **task:** Asociada a una tarea específica dentro de una historia de usuario. Ejemplo: `task/vista-agendar-recoleccion`.

Para asignar una rama a una *issue*, sigue estos pasos:

1. Ve a la *issue* correspondiente.

<p align="center">
  <img src="https://github.com/ZephyrusP2/Botellas-de-Amor/assets/85181687/31792665-7676-46a3-b67b-796b05a30ec7" />
</p>

2. En el apartado de desarrollo, haz clic en *Create a branch for this issue or link a pull request*.

<p align="center">
  <img src="https://github.com/ZephyrusP2/Botellas-de-Amor/assets/85181687/619671b9-04de-435d-b7f9-832c9a25683b" />
</p>

3. Si es una `feature`, configura la rama para que se derive de la rama principal (*main*) y crea la rama para comenzar a trabajar en la historia de usuario.

<p align="center">
  <img src="https://github.com/ZephyrusP2/Botellas-de-Amor/assets/85181687/1956bfa9-a412-48e3-95a0-b4f85c391dfa" />
</p>

4. Si es una `task`, primero crea una *issue* para esa tarea. En el comentario de la *issue*, haz clic en el punto y selecciona *Convert to issue*. Se explica mejor en [este video](https://youtu.be/SSza2dRsBok?si=TMpDVcAb_bn5xrdN&t=15)

5. Luego, sigue el mismo proceso del paso 3, pero con la rama de la historia de usuario como la rama objetivo.

**IMPORTANTE:** Las pull request que se hacen a la rama main tienen que ser revisada por el arquitecto (Miguel Sosa), para comprobar que se haya cumplido con los lineamientos acá escritos.