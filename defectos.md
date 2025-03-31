<div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-ce597b4c-7fff-0b2a-b045-fc1cf3cfd549">
Código | Defectos | Código | Defectos
-- | -- | -- | --
FU-001 | La funcionalidad permite guardar la configuración del sitio incluso cuando los campos de título y descripción están vacíos, lo que puede afectar la identidad y el posicionamiento del sitio en motores de búsqueda. | FU-011 | Al momento de registrar dominios de correo en el cajón de texto, la funcionalidad permite ingresar dominios con caracteres especiales y terminaciones no válidas.
FU-002 | La funcionalidad no permite filtrar desde un comienzo los formatos permitidos de las imágenes antes de cargarlas. | FU-012 | La funcionalidad permite crear un Registro de Metadata cuando no se registra información en el título y la descripción.
FU-003 | En la funcionalidad al momento de seleccionar una imágen para la tarjeta, el explorador de archivos no filtra por tipo de archivo en primera instancia, lo que permite seleccionar archivos no válidos como imagen. | FU-013 |  
FU-004 |   | FU-014 | La aplicación permite agregar tags repetidos. Cuando se guarda la aplicación cambia el slug si éste ya existe.
FU-005 | La funcionalidad permite privatizar el sitio sin aplicar restricciones a la seguridad de la contraseña, permitiendo el uso de claves demasiado simples o sin una longitud mínima o máxima definida, lo que podría comprometer el acceso seguro al contenido. | FU-015 | Al momento de agregar miembros, la funcionalidad de crear miembro permite escribir nombres muy largos y con caracteres especiales, así como tags asociados con las mismas características (extensos y con carácteres especiales)
FU-006 | La funcionalidad no limita el número de caracteres agregados en la sección. Lo que puede evitar una correcta y fácil visualización de los títulos de las secciones. | FU-016 |  
FU-007 | No hay límite en la cantidad de caracteres en enlaces, permitiendo textos extensos que afectan la visualización. | FU-017 |  
FU-008 |   |   |  
FU-009 | La funcionalidad permite crear un Newsletter sin incluir una descripción, lo que puede afectar la claridad del contenido y reducir el interés de los suscriptores al no proporcionar contexto sobre el boletín. |   |  
FU-010 | La funcionalidad tiene por defecto el correo y la contraseña del usuario administrador, lo que además de ser un fallo de seguridad puede provocar una confusión al momento de saber si ya se ingresaron los datos previamente. |   |  

</div>