# 1. Definición del Producto 📱♻

## Sección 1. Generalidades del proyecto

### 1.1  Descripción del problema y su solución (software)


Botellas de amor es una fundación, dedicada a la transformación de plásticos en viviendas, parques infantiles y mobiliario en plástico reciclado.

Actualmente dicha fundación cuenta son una página web (https://botellasdeamor.org/) donde se encuentra toda la información sobre ellos, pero tienen un problema y es que la mayoría de los usuarios no conocen como llenar una botella de amor o de qué manera pueden contribuir a esta causa. además, tampoco conocen cuales son los puntos de acopio a los que pueden llevar sus botellas, ni los proyectos en los cuales actualmente botellas de amor están trabajando, esto causa que las personas se desmotiven y dejen de contribuir.
Adicionalmente, Botellas de Amor enfrenta desafíos en la gestión de de datos relacionados con las personas u organizaciones que los apoyan. El problema esta en el uso de hojas de calculo de Excel para el almacenamiento de la información sobre la cantidad de botellas de amor que cada donante ha aportado hasta la fecha. Este enfoque se revela como una tarea engorrosa tanto para los administradores como para aquellos encargados de llevar los registros.

Para abordar esta problemática, el equipo zephyrus busca desarrollar una aplicación móvil la cual estar diseñada para inspirar, informar y facilitar la participación activa en la iniciativa de aprovechar las botellas y envolturas plásticas para la producción de eco ladrillos. Esta aplicación tiene como objetivo dar a conocer a todos los usuarios la manera en la que pueden impactar en un acto de amor por el ambiente. Con esta aplicación buscamos que todos los usuarios aparte de que conozcan la fundación también logren de una manera más sencilla informarse sobre cómo pueden aportar con sus eco ladrillos y ver cuáles son los proyectos en los que se están trabajando actualmente La aplicación también proporcionará un mapa que muestra los puntos de acopio más cercanos a la ubicación actual del usuario, permitiéndoles seleccionar uno y recibir indicaciones para llegar. También, se busca generar un interés especial en cada uno de los usuarios al revelar la huella de carbono en la que han aportado hasta el momento. Esta se manejará como un puntaje el cual aumentara a medida que contribuyan con sus botellas de amor, y de esta manera se brindara la posibilidad de visualizar quienes son las personas y organizaciones que lideran en donaciones de botellas de amor hasta la fecha.


### 1.2  Personas y roles del proyecto

| Persona | Contacto | Rol|
|-----------|-----------|-----------|
| Manuel Arango Gómez | marangog3@eafit.edu.co  | Scrum Master |
| Sergio Córdoba Muriel | sacordobam@eafit.edu.co | Tester |
| David González Tamayo | dgonzalez2@eafit.edu.co | Programador |
| Miguel Jaramillo Arenas | mjaramil20@eafit.edu.co | UX |
| Miguel Sosa Villegas | msosav@eafit.edu.co | Arquitecto |
| Nicolas Tovar Almanza | ntovara@eafit.edu.co | Programador |

### 1.3  Público objetivo y contexto

**Usuario Individual o Grupo Familiar**
* Deberán de registrarse a la aplicación, donde se les pedirán unos datos personales y se les asignaran id único, luego del registro podrán ver: la información a cerca de la fundación, videos donde se explicara el proceso de realización de los Ecoladrillos, tendrán acceso a un mapa donde se mostraran los puntos de acopio mas cercanos a su ubicación actual según el tipo de usuario, abra apartados donde lograran ver su puntaje que se relaciona con la huella de carbono que llevan hasta el momento, con la posibilidad de ver el ranking de los usuarios individuales, familias y organizaciones que mas han aportado con sus donaciones. Si el usuario es una organización, la aplicación le permitirá agendar una fecha de recolección de las botellas. Por ultimo se les mostrara la proyección de cuál sería su apoyo a la huella de carbono según el año que el usuario elija.


**Operadores de recolección**
* Se les asignara un usuario y una contraseña la cual será entregada por un administrador, permitiéndoles tener acceso a una pagina web, donde deberán pedirle al usuario el id único el cual fue generado posterior al registro, para luego asignar la cantidad o peso de las botellas entregadas por el usuario.


**Administradores**
* Contaran con una pagina web, donde tendrán la posibilidad de agregar nuevos operadores de recolección, podrán ver la información de cada operador, agregar o eliminar puntos de acopio o proyectos, ver una proyección a futuro del numero de colaboradores que tendrá al final del año o el numero de botellas que se pueden llegar a recolectar en una fecha asignada.


### 1.4  Descripción del proceso de interacción

![Diagrama de Flujos](https://github.com/msosav/Botellas-de-Amor/assets/140736786/36bb0461-9c66-44db-960d-9feafee153fb)

### 1.5  Glosario de Términos

## Sección 2. Determinación de necesidades
## Sección 3: User Story Mapping y backlog de producto
### 3.1 Story mapping
### 3.2 Backlog de producto

## Sección 4. Sprint Backlog
## Sección 5. Prototipos Iniciales


# 2. Arquitectura 🌐🧠 (v 1.0)

## Sección 1. Alcance

## Sección 2. Descripción de componentes

- **Backend:** Contendrá toda la lógica del negocio, la conexión con la base de datos y todo el procesamiento de los datos. Será Django el framework que se usará.

- **Frontend**

  - *Vista de administrador:* Manejará la parte de adición de puntos de disposición, la visualización de datos relevantes con respecto a las estadísticas de recolección y podrá controlar los kilos que entrega cada persona. Será React la librería que se usará.

  - *Aplicación:* Manejará la parte de la cuenta de botellas por usuarios, además de los usuarios que más han reciclado. Será React Native el framework que se usará.

### 2.1 Estilos Arquitectónicos Usados

<table>
  <tr align="left">
    <th>Tipo de aplicación</th>
    <td>Móvil y Web</td>
  </tr>
  <tr align="left">
    <th>Estilo arquitectónico</th>
    <td>
      <ul>
        <li>SOA</li>
        <li>Cliente Servidor</li>
        <li>Orientada a Objetos</li>
      </ul>
    </td>
  </tr>
  <tr align="left">
    <th>Lenguaje de programación</th>
    <td>Python y JavaScript</td>
  </tr>
  <tr align="left">
    <th>Aspectos técnicos</th>
    <td>La base de datos será relacional (SQLite3), se usarán modelos de clusterización</td>
  </tr>
  <tr align="left">
    <th>Frameworks</th>
    <td>
      <ul>
        <li>Django</li>
        <li>React</li>
        <li>React Native</li>
      </ul>
  </td>
  </tr>
</table>

### 2.2 Vista Lógica - Diagrama de Clases de Diseño
### 2.3 Vista Lógica - Diagrama Entidad-Relación (Modelo de datos o de persistencia)
### 2.4 Modelo C4


# 3. Plan de Prueba 📋🕒

## Sección 1. Introducción

### 1.1 Propósito
### 1.2 Ámbito
### 1.3 Definiciones, acrónimos y abreviaturas


## Sección 2. Requerimientos de las pruebas


## Sección 3. Estrategia de prueba

### 3.1 Tipos de pruebas y técnicas
### 3.2 Herramientas

## Sección 4. Recursos

### 4.1 Recursos hardware
### 4.2 Recursos software
### 4.3 Herramientas de soporte
### 4.4 Configuración de entornos de prueba
### 4.5 Recursos Humanos

## Sección 5. Actividades de Pruebas

## Sección 4. Resultados de las Pruebas

## Sección 4. Tareas de la etapa de prueba
