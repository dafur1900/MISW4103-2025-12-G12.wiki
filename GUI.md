Para generar el mapa de navegación GUI, se decidió crear un documento en formato HTML que leyera desde un archivo Mermaid (.mmd). Este tipo de archivo es un lenguaje de marcado ligero que permite crear diagramas y visualizaciones a partir de texto simple, facilitando la documentación y representación de estructuras complejas. 
Las imágenes provenientes de la navegación en GHOST se organizaron localmente siguiendo una estructura de carpetas que reflejaba la jerarquía de navegación del sitio. 
Posteriormente, se desarrolló un script en Python que recorría recursivamente esta estructura de carpetas y generaba el archivo Mermaid correspondiente, representando visualmente la arquitectura del sitio. 
Luego, se creó un archivo HTML que, mediante scripts en JavaScript, interpretaba y visualizaba el diagrama generado por Mermaid. 
Para asegurar la disponibilidad en línea de estas imágenes, se estableció un Bucket en Google Cloud Storage y, utilizando el SDK de Google, se implementó un proceso de sincronización constante entre la carpeta local y el bucket, garantizando que las imágenes y archivos estuvieran siempre actualizados y accesibles en la nube.
Para visualizar el html resultante utilice el siguiente [Link](https://dafur1900.github.io/MISW4103-2025-12-G12/gui/mermaid.html).


