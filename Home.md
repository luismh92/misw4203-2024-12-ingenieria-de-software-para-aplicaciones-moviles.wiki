## Proyecto Corta Estancia
### Integrantes


| Nombre                         | Correo                     |
| ------------------------------ | -------------------------- |
| [Luis Alberto Mendoza Hernandez](https://github.com/luismh92) | l.mendozah@uniandes.edu.co - SM |
| [Brayan Camilo Castro Sanchez](https://github.com/CamiloCastro-MISO)  | bc.castro@uniandes.edu.co - DevOps  |
| [Hernan David Martinez Dominguez](https://github.com/Hernan-martinezd)   | hd.martinezd1@uniandes.edu.co - Desarollador |
| [Juan Manuel Bermudez Vasquez](https://github.com/juanmabermudez)    | jm.bermudezv1@uniandes.edu.co - Desarollador |

## Flujo de Trabajo Gitlab Flow

### Ramas
| Nombre rama | Propósito |
| --- | --- |
| main (persistente)| Rama principal del proyecto que simula producción |
| test (persistente)| Rama de pruebas del proyecto para desplegar en heroku |
| develop (persistente) | Rama de desarrollo, donde se centralizan los features |
| release#.# (persistente)| Rama basada en la rama develop, antes de hacer un merge a main  |
| feature/HU# (temporal) | Rama para detallar una historia de usuario, especifica |
| hotfix (temporal) | Rama para solucionar eventualidades antes de la entrega |
| feature/R-H#H#H# (temporal) | Rama para incluir los datos aleatorios a cada uno de los unittest asociados |
| feature/bugfix-description (temporal)| Rama para solucionar los issues y comentarios realizados por el monitor|

### Acuerdos

| Acción | Quién | Cuándo | Dónde |
| --- | --- | --- | --- |
| CLONE | [Luis Alberto Mendoza Hernandez](https://github.com/luismh92), [Brayan Camilo Castro Sanchez](https://github.com/CamiloCastro-MISO), [Hernan David Martinez Dominguez](https://github.com/Hernan-martinezd), [Juan Manuel Bermudez Vasquez](https://github.com/juanmabermudez)  | Al inicio del proyecto para poder trabajar en el de forma local | Localmente |
| PULL | [Luis Alberto Mendoza Hernandez](https://github.com/luismh92), [Brayan Camilo Castro Sanchez](https://github.com/CamiloCastro-MISO), [Hernan David Martinez Dominguez](https://github.com/Hernan-martinezd), [Juan Manuel Bermudez Vasquez](https://github.com/juanmabermudez) | Antes de comenzar a trabajar en cambios o antes de hacer un push | Localmente |
| BRANCH | [Luis Alberto Mendoza Hernandez](https://github.com/luismh92), [Brayan Camilo Castro Sanchez](https://github.com/CamiloCastro-MISO), [Hernan David Martinez Dominguez](https://github.com/Hernan-martinezd), [Juan Manuel Bermudez Vasquez](https://github.com/juanmabermudez) | Antes de trabajar en una nueva característica o corrección | Localmente |
| CHECKOUT | [Luis Alberto Mendoza Hernandez](https://github.com/luismh92), [Brayan Camilo Castro Sanchez](https://github.com/CamiloCastro-MISO), [Hernan David Martinez Dominguez](https://github.com/Hernan-martinezd), [Juan Manuel Bermudez Vasquez](https://github.com/juanmabermudez) | Cuando se desea cambiar entre ramas | Localmente |
| ADD | [Luis Alberto Mendoza Hernandez](https://github.com/luismh92), [Brayan Camilo Castro Sanchez](https://github.com/CamiloCastro-MISO), [Hernan David Martinez Dominguez](https://github.com/Hernan-martinezd), [Juan Manuel Bermudez Vasquez](https://github.com/juanmabermudez) | Después de realizar cambios en archivos | Localmente |
| PULL | [Luis Alberto Mendoza Hernandez](https://github.com/luismh92), [Brayan Camilo Castro Sanchez](https://github.com/CamiloCastro-MISO), [Hernan David Martinez Dominguez](https://github.com/Hernan-martinezd), [Juan Manuel Bermudez Vasquez](https://github.com/juanmabermudez)| Antes de hacer commit | Localmente |
| COMMIT | [Luis Alberto Mendoza Hernandez](https://github.com/luismh92), [Brayan Camilo Castro Sanchez](https://github.com/CamiloCastro-MISO), [Hernan David Martinez Dominguez](https://github.com/Hernan-martinezd), [Juan Manuel Bermudez Vasquez](https://github.com/juanmabermudez) | Después de agregar los cambios y antes de hacer push | Localmente |
| PUSH | [Luis Alberto Mendoza Hernandez](https://github.com/luismh92), [Brayan Camilo Castro Sanchez](https://github.com/CamiloCastro-MISO), [Hernan David Martinez Dominguez](https://github.com/Hernan-martinezd), [Juan Manuel Bermudez Vasquez](https://github.com/juanmabermudez) | Después de realizar uno o varios commits | Localmente |
| PULL REQUEST | [Luis Alberto Mendoza Hernandez](https://github.com/luismh92), [Brayan Camilo Castro Sanchez](https://github.com/CamiloCastro-MISO), [Hernan David Martinez Dominguez](https://github.com/Hernan-martinezd), [Juan Manuel Bermudez Vasquez](https://github.com/juanmabermudez) | Cuando se deseen integrar los cambios de una rama a main o develop | GitHub |
| APPROVE | [Luis Alberto Mendoza Hernandez](https://github.com/luismh92), [Brayan Camilo Castro Sanchez](https://github.com/CamiloCastro-MISO), [Hernan David Martinez Dominguez](https://github.com/Hernan-martinezd), [Juan Manuel Bermudez Vasquez](https://github.com/juanmabermudez) | Después de revisar y validar los cambios en un pull request. Si uno crea el PR, el otro aprueba. | GitHub |
| COMMENTS | [Luis Alberto Mendoza Hernandez](https://github.com/luismh92), [Brayan Camilo Castro Sanchez](https://github.com/CamiloCastro-MISO), [Hernan David Martinez Dominguez](https://github.com/Hernan-martinezd), [Juan Manuel Bermudez Vasquez](https://github.com/juanmabermudez) | Si se requieren cambios o aclaraciones en el pull request | GitHub |
| MERGE | [Luis Alberto Mendoza Hernandez](https://github.com/luismh92), [Brayan Camilo Castro Sanchez](https://github.com/CamiloCastro-MISO), [Hernan David Martinez Dominguez](https://github.com/Hernan-martinezd), [Juan Manuel Bermudez Vasquez](https://github.com/juanmabermudez) | Una vez que el pull request ha sido aprobado | GitHub |

