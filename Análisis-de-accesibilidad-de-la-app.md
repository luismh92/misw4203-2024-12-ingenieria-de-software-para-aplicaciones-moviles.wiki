# Reporte del análisis de accesibilidad de la aplicación
# Grupo 12


* Camilo Castro
* Luis Alberto Mendoza
* Camilo Peña
* Hernán Martínez




Para este reporte, consideremos varios aspectos importantes que afectan la accesibilidad en una aplicación móvil, especialmente en términos de visualización de contenido y uso de interfaces. A continuación, se presentan los hallazgos y recomendaciones:

## Hallazgos
Compatibilidad con modo oscuro y claro:

El uso de isSystemInDarkTheme() para determinar si el sistema está en modo oscuro es una buena práctica para asegurar que la interfaz se adapte a las preferencias del usuario.
El código cambia el color del texto entre blanco y negro según el modo del sistema, lo cual mejora la legibilidad en ambos modos.
Descripciones de contenido visual:

La Image tiene un contentDescription establecido como "Album Cover". Esto es útil para lectores de pantalla, pero podría ser más descriptivo para proporcionar más contexto.
Uso de colores:

Aunque el cambio de color según el tema es útil, el código podría beneficiarse de una mejor gestión de colores para asegurar un contraste adecuado. Actualmente, sólo cambia entre blanco y negro, sin considerar otros posibles esquemas de color que podrían mejorar aún más la accesibilidad.
Tamaño y espaciado de los componentes:

El uso de padding y height para el espaciado entre elementos mejora la legibilidad y usabilidad del contenido.
Sin embargo, se debe asegurar que los tamaños de texto sean suficientemente grandes y legibles, especialmente para usuarios con problemas de visión.
## Recomendaciones
### Descripciones más detalladas para imágenes:

Mejorar la contentDescription de la imagen para proporcionar más contexto. Por ejemplo:

``` python
kotlin
Copy code
Image(
    painter = rememberImagePainter(artist.image),
    contentDescription = "Cover image for the album by ${artist.name}",
    modifier = Modifier.height(200.dp).fillMaxWidth(),
    contentScale = ContentScale.Crop
)
```

### Contraste de colores:

Asegurarse de que el contraste de color entre el texto y el fondo cumpla con las pautas de accesibilidad, como las recomendaciones de la WCAG (Web Content Accessibility Guidelines). Esto podría incluir el uso de colores con mayor contraste si es necesario.
### Tamaño de texto:

Verificar que los tamaños de texto sean suficientemente grandes y ajustables. Se podría utilizar TextStyle y configuraciones dinámicas para permitir ajustes según las necesidades del usuario.
Manejo de errores y mensajes de alerta:

Incluir mensajes de error accesibles y claros para acciones que podrían fallar o necesitar confirmación, asegurando que sean legibles y comprensibles para todos los usuarios.
### Accesibilidad general:

Probar la aplicación con herramientas de accesibilidad, como lectores de pantalla, para asegurarse de que todos los elementos de la interfaz son accesibles y navegables.
Incluir pruebas de accesibilidad automatizadas y manuales en el proceso de desarrollo para identificar y solucionar problemas.
Código mejorado
Incorporando algunas de las recomendaciones, el código podría ajustarse de la siguiente manera:

``` python
kotlin

@Composable
fun ArtistDetailScreen(artist: Artist, onDismissRequest: () -> Unit) {
    val isDark = isSystemInDarkTheme()
    val color = if (isDark) Color.White else Color.Black
    AlertDialog(
        onDismissRequest = { onDismissRequest() },
        title = {
            Text(text = artist.name, color = color)
        },
        text = {
            Column(modifier = Modifier.padding(16.dp)) {
                Image(
                    painter = rememberImagePainter(artist.image),
                    contentDescription = "Cover image for the album by ${artist.name}",
                    modifier = Modifier.height(200.dp).fillMaxWidth(),
                    contentScale = ContentScale.Crop
                )
                Spacer(modifier = Modifier.height(16.dp))
                Text(text = artist.name, style = MaterialTheme.typography.h6, color = color)
                Text(text = "BirthDate: ${artist.birthDate}", style = MaterialTheme.typography.body2, color = color)
                Text(text = artist.description, style = MaterialTheme.typography.body1, color = color)
            }
        },
        confirmButton = {
            Button(onClick = { onDismissRequest() }) {
                Text("Cerrar", color = color)
            }
        }
    )
}
```

Con estas mejoras, el código debería ser más accesible y proporcionar una mejor experiencia de usuario, especialmente para aquellos con discapacidades visuales.

## App Scanner

Luego de correr la aplicación nos sugiere cambios a nivel visual como se aprecia en la siguiente imagen

![WhatsApp Image 2024-05-26 at 11 23 53 PM](https://github.com/luismh92/misw4203-2024-12-ingenieria-de-software-para-aplicaciones-moviles/assets/143357035/09160ef3-cb62-4136-b01f-8e82acbd3260)

