## Sección 1. Introducción

### 1.1 Propósito

El siguiente documento describe el plan de pruebas para una aplicación móvil de una fundación llamada Botellas de Amor, dedicada a la transformación de plásticos en viviendas, parques infantiles y mobiliario en plástico reciclado. En concreto define los siguientes objetivos específicos.

- Identifica los elementos que van a ser testeados.
- Especifica cuales van a ser las pruebas que van a ser implementadas durante el proceso de pruebas.
- Se logra concluir con los resultados que se obtienen de dichas pruebas.

### 1.2 Ámbito

El siguiente plan de pruebas describe pruebas de tipo de unidad, de sistema y experiencia de usuario. El objetivo es testear los requisitos que fueron definidos y los casos de uso.

### 1.3 Definiciones, acrónimos y abreviaturas

Revisar el glosario de términos

## Sección 2. Requerimientos de las pruebas

La lista enunciada a continuación, muestra los elementos que van a ser parte del plan de pruebas (casos de uso, requisitos funcionales y requisitos no funcionales). 

**Pruebas de integridad de los datos**
- Verificar el acceso a la aplicación móvil de botellas de amor
- Verificar la correcta recuperación de los datos para su visualización
- Verificar que la lectura de los datos sea correcta

**Pruebas de funcionalidad**
- Verificar la historia de usuario CRUD Usuarios [HU1]()
- Verificar la historia de usuario Asignación ID único [HU2]()
- Verificar la historia de usuario Iniciar sesión en la aplicación [HU3]()
- Verificar la historia de usuario Imágenes de los puntos de acopio [HU4]()
- Verificar la historia de usuario Visualizar proyectos actuales [HU5]()
- Verificar la historia de usuario Visualizar información sobre la fundación [HU6]()
- Verificar la historia de usuario Conocer como se hacen los ecoladrillos [HU7]()
- Verificar la historia de usuario Mapa de puntos de acopio más cercanos [HU8]()
- Verificar la historia de usuario Indicaciones de como llegar al punto de acopio más cercano [HU9]()
- Verificar la historia de usuario Registrar la cantidad y peso de las botellas de amor entregadas [HU10]()
- Verificar la historia de usuario Solicitar el ID único del usuario para el registro [HU11]()
- Verificar la historia de usuario CRUD puntos de acopio [HU12]()
- Verificar la historia de usuario Visualizar aporte de huella de carbono [HU13]()
- Verificar la historia de usuario Visualizar los usuarios que más aportan a la fundación [HU14]()
- Verificar la historia de usuario Agendar cita para la recolección [HU15]()
- Verificar la historia de usuario Aporte posible del usuario a futuro [HU16]()
- Verificar la historia de usuario Usuarios que más aportarán a futuro [HU17]()
- Verificar la historia de usuario CRUD proyectos [HU18]()
- Verificar la historia de usuario Cantidad de organizaciones vinculadas a futuro [HU19]()
- Verificar la historia de usuario CRUD administradores [HU20]()
- Verificar la historia de usuario Asignación de cuentas a operadores de recolección [HU21]()
- Verificar la historia de usuario Inicio de sesión para operadores de recolección [HU22]
- Verificar la historia de usuario Gestión y creación de retos para los usuarios [HU23]()
- Verificar la historia de usuario Visualización de retos [HU24]()

**Pruebas de interfaz de usuario**
- Verificar que que cada historia de usuario se entienda fácilmente
- Verificar que todas las pantallas funcionen correctamente
- Verificar todas las historias de usuario

**Pruebas de desarrollo**
- Documento de Visión, Producto: "Un diseño familiar para todos los usuarios"
- Documento de Visión, Producto: "Aplicación de fácil uso para los usuarios"
- Documento de Visión, Producto: "Fácil inscripción para las instituciones y/u organizaciones"

## Sección 3. Estrategia de prueba

En esta sección se presenta el enfoque/criterios que vamos a tener para probar el sistema de software. Aquí se define como se harán las pruebas.

### 3.1 Tipos de pruebas y técnicas

#### 3.1.1 Pruebas de integridad de los datos

- _**Objetivo:**_ probar que el acceso a la base de datos sea el correcto.
- _**Técnicas:**_ probar cada método de invocación a la base de datos con dato válidos e inválidos para asegurar que el resultado sea el correcto.
- _**Criterios de finalización:**_ todos los métodos y procedimientos funcionan como estaban establecidos y sin errores.
- _**Consideraciones:**_ se deben invocar los métodos manualmente y se debería utilizar una base de datos de tamaño pequeño para una correcta visualización de los resultados.

#### 3.1.2 Pruebas de funcionalidad

Estas pruebas se enfocan en cualquier requisito, historia de usuario o regla de negocio. El objetivo es verificar el correcto funcionamiento de las reglas de negocio. Se van a revisar tanto la interfaces de usuario como sus respectivos resultados.

- _**Objetivo:**_ verificar la correcta navegación entre pantallas, procesamiento de datos y su recuperación
- _**Técnicas:**_ ejecutar cada historia de usuario o flujo de datos para evaluar su funcionamiento, el retorno de datos adecuados y las reglas de negocio aplicadas
- **_Criterios de finalización:_** todas las pruebas definidas se aplicaron y se identificaron los errores
- _**Consideraciones:**_ ninguna

#### 3.1.3 Pruebas de interfaz de usuario

Se busca verificar la interacción del usuario con la aplicación móvil. El objetivo es asegurarse de que al usuario se le permite navegar por todas las pantallas de la aplicación

- _**Objetivo:**_ las diferentes pantallas muestran la información adecuada respecto a las reglas de negocio, requisitos e historias de usuario
- _**Técnicas:**_ pruebas para cada pantalla con la finalidad de ver su funcionamiento
- **_Criterios de finalización:_** todas las pantallas fueron verificadas y su funcionamiento es el adecuado
- _**Consideraciones:**_ ninguna

#### 3.1.4 Pruebas de desarrollo

El objetivo es medir los tiempos de respuesta de la aplicación, asegurarse que el sistema tiene un rendimiento óptimo para el usuario

- _**Objetivo:**_ validar los tiempos de respuesta con carga normal y un gran volumen de trabajo
- _**Técnicas:**_ varias iteraciones para incrementar el número de transacciones
- **_Criterios de finalización:_** se llevaron a cabo todas las pruebas sin errores y en tiempos establecidos
- _**Consideraciones:**_ ninguna

### 3.2 Herramientas

| Tipo de prueba | Herramienta |
|---------------------------------|--------------------|
| Microsoft Project | Gestión del proyecto |
| Herramienta DBMS | Oracle |
| Interfaz de usuario | Test Complete |
| Funcionales | JUnit y Optimize it |
| Rendimiento | Test Load |

## Sección 4. Recursos

### 4.1 Recursos hardware

| Recurso | Cantidad | Nombre y tipo |
|---------|----------|---------------|
| PC | 1 | Diseño y ejecución de las pruebas |

### 4.2 Recursos software

| Nombre del elemento software | Tipo y otras notas |
|---------------------------------|--------------------|
| Visual Studio Code | Desarrollo del proyecto |
| Microsoft Project | Gestión del proyecto |
| Oracle | Herramienta DBMS |
| Test Complete | Interfaz de usuario |
| JUnit y Optimize it | Funcionales |
| Test Load | Rendimiento |

### 4.3 Herramientas de soporte
Ninguna
### 4.4 Configuración de entornos de prueba
Ninguna
### 4.5 Recursos Humanos

| Rol | Mínimos Recursos Recomendados | Responsabilidades específicas o comentarios |
|-----|-------------------------------|---------------------------------------------|
| Programador | 2 | Desarrollo de la lógica de negocio de la aplicación |
| Probador (Tester) | 1 | Ejecutar pruebas, recuperar los errores y documentar los defectos |
| Arquitecto | 1 | Construir el plan de desarrollo de la aplicación/proyecto (reglas de desarrollo)|
| SCRUM Master | 1 | Hace la división de tareas del proyecto |
| Diseñador UX | 1 | Se encarga de realizar prototipos, mockups o interfaces de la aplicación |

## Sección 5. Actividades de Pruebas

| Actividad | Esfuerzo (p/d) | Fecha de comienzo | Fecha de finalización |
|-----------|----------------|-------------------|-----------------------|
| Planificación de la prueba | | 12 de marzo | 15 de marzo |
| Diseño de la prueba | | 12 de abril | 20 de abril |
| Implementación de la prueba | | 2 de mayo | 20 de mayo
| Ejecución de la prueba | | 1 de junio | 15 de junio |
| Evaluación de la prueba | | 3 de junio | 17 de junio |

## Sección 6. Resultados de las Pruebas

| Documento de desarrollo de software | Desarrollador | Revisión | Fecha |
|-----------|----------------|-------------------|-----------------------|
| Plan de prueba | |  | 20 de marzo |
| Casos de prueba | | | 25 de mayo |
| Informe de evaluación de pruebas | | | 20 de junio
| Modelo de prueba | | | 16 de junio |

## Sección 7. Tareas de la etapa de prueba

Las tareas que se realizan en cada una de las etapas son:

**Planificación de las pruebas**
- Identificar requisitos para las pruebas
- Valorar riesgos
- Desarrollar la estrategia de pruebas
- Identificar los recursos necesarios para realizar las pruebas
- Planificar los tiempos
- Desarrollar el plan de pruebas

**Diseño de las pruebas**
- Análisis de la carga de trabajo
- Ejecución de pruebas
- Establecer los casos de prueba

**Implementación de las pruebas**
- Definir el entorno de prueba
- Establecer los datos de prueba

**Ejecución de las pruebas**
- Verificar los resultado
- Registrar defectos
- Ejecutar las pruebas con los datos establecidos

**Evaluación de las pruebas**
- Analizar defectos
- Determinar si se alcanzaron los objetivos
- Crear los informes de evaluación de las pruebas