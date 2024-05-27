# Reflexión sobre la estimación de la Iteración 2

## Contexto del Proyecto
El proyecto se divide en tres iteraciones, y la Iteración 2 contempló la implementación de cinco Historias de Usuario (HUs):

HU00 - Página Login
HU01 - Consultar Catálogo de Álbumes
HU02 - Consultar la Información Detallada de un Álbum
HU03 - Consultar el Listado de Artistas
HU05 - Consultar el Listado de Coleccionistas
Para la Iteración 3, se implementaron las siguientes HUs adicionales:

HU04 - Consultar la Información Detallada de un Artista
HU06 - Consultar la Información Detallada de un Coleccionista
HU08 - Asociar Tracks con un Álbum
Esto hace un total de 8 HUs implementadas a lo largo del proyecto.

## Análisis de la Iteración 2
### Estimación y Cumplimiento
La Iteración 2 fue crucial ya que abordó una gran parte de las funcionalidades básicas del sistema. Veamos cómo se desarrolló cada HU:

#### HU00 - Página Login

Complejidad: Media
Reflexión: Esta historia implicaba la implementación de una funcionalidad de autenticación básica y selección de tipo de usuario. Esto debería haber sido un componente bien estimado ya que no involucra integraciones complejas.
#### HU01 - Consultar Catálogo de Álbumes

Complejidad: Media-Alta
Reflexión: La navegación y visualización de un catálogo puede implicar manejo de bases de datos y una interfaz de usuario intuitiva. Este tipo de historias suelen tener más desafíos de lo anticipado.
#### HU02 - Consultar la Información Detallada de un Álbum

Complejidad: Media
Reflexión: Similar a la HU01, pero más específica. Probablemente bien estimada si la base de datos ya estaba configurada correctamente.
#### HU03 - Consultar el Listado de Artistas

Complejidad: Media
Reflexión: Requiere una funcionalidad de búsqueda y listado, lo cual es similar a HU01 pero con un conjunto de datos diferente.
#### HU05 - Consultar el Listado de Coleccionistas

Complejidad: Media
Reflexión: Es similar en estructura a HU03. Si ya se tiene experiencia con la implementación de listados, debería ser más manejable.
## Dificultades y Aprendizajes
### Dificultades:

### Integraciones: La integración de las diferentes vistas con el backend puede haber sido un desafío, especialmente si hubo inconsistencias en los datos o cambios en los requisitos.
### Diseño de UI/UX: Crear una interfaz intuitiva que permita una navegación fácil puede ser más complicado de lo esperado.
Pruebas y Corrección de Errores: La depuración de errores y la optimización de la aplicación pueden haber tomado más tiempo de lo estimado.
### Aprendizajes:

#### Mejor Estimación: 
La complejidad de las HUs puede subestimarse fácilmente. Es esencial desglosar cada HU en tareas más pequeñas y detalladas para obtener una mejor estimación.
#### Gestión de Dependencias: 
Asegurarse de que todas las dependencias, como la configuración de bases de datos y la lógica de negocio, estén en su lugar antes de comenzar con la implementación de las HUs.
#### Revisión Continua: 
Realizar revisiones periódicas del progreso para ajustar estimaciones y abordar problemas antes de que se acumulen.

### Reflexión General y Recomendaciones para Futuras Iteraciones

#### Planificación Detallada: 
Cada HU debe desglosarse en tareas más pequeñas y específicas durante la planificación para obtener una mejor comprensión de la carga de trabajo.

#### Gestión de Riesgos: 

Identificar posibles riesgos y desafíos desde el principio y tener planes de contingencia.

#### Revisión y Ajuste: 

Realizar retrospectivas al final de cada iteración para identificar lo que funcionó bien y lo que no, y ajustar la planificación futura en consecuencia.

#### Colaboración y Comunicación: 

Fomentar una comunicación clara y constante entre todos los miembros del equipo para asegurar que todos estén alineados y puedan abordar problemas juntos de manera eficiente.

### Conclusión

La Iteración 2 parece haber sido bien ejecutada, con una selección equilibrada de HUs que abordaron tanto funcionalidades básicas como complejas. Las lecciones aprendidas y los desafíos encontrados en esta iteración deben ser utilizados para optimizar la planificación y ejecución de las futuras iteraciones, asegurando una entrega final de alta calidad.