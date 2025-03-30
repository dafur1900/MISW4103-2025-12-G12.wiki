# Funcionalidades de Ghost

## Funcionalidades y Casos de Prueba

| ID     | Funcionalidad         | Caso Positivo | Caso Negativo |
|--------|----------------------|---------------|---------------|
| FU-001 | **Title & Description** | Configurar el Title & Description con un texto medianamente coherente.  
[Ver imagen](https://drive.google.com/file/d/1UEMTSMkpCGDF0gseleebVPBxu3q7-Qde/view?usp=drive_link) | Configurar el Title & Description sin texto en ninguno de los campos.  
[Ver imagen](https://drive.google.com/file/d/1YU64IMwqlabDR5UYXsxd_DOfpvvHvSIi/view?usp=drive_link)  |
| FU-002 | **X Card** | Configura la imagen, título y descripción de cómo aparecerá el contenido cuando se comparta en X.  
[Ver imagen](https://drive.google.com/file/d/1hLIm9w9Eoc6_xact2jiU7QT2lsrlB7au/view) | Subir un archivo con un formato no soportado como imagen de la tarjeta.  
[Ver imagen](https://drive.google.com/file/d/1skw9nCLkWlJ6CfBUxQ7vfK_GOU81tmGT/view) |
| FU-003 | **Facebook Card** | Se presenta un pequeño formulario con la información de título, descripción e imagen. Una vez se enlace una cuenta de Facebook al blog, se creará una entrada automática.  
[Ver imagen](https://drive.google.com/file/d/1h4Wiq9rIegwbwRm9Ucn5OVFmRmpA3BGH/view?usp=drive_link) | Agregar como imagen un archivo de formato inválido a la tarjeta.  
[Ver imagen](https://drive.google.com/file/d/1zSKfN-NovYUAY0G15orgeizOnE1s_wq7/view?usp=drive_link) |
| FU-004 | **Social Account** | Configuración usando la funcionalidad de Social Accounts de Ghost agregando perfiles de Facebook y X.  
[Ver imagen](https://drive.google.com/file/d/1ssvSuIl--7tXMB0DyVK1xuefj2w42-wU/view?usp=drive_link) | Agregar enlaces de perfil falsos o de otras plataformas no permitidas.  
[Ver imagen](https://drive.google.com/file/d/1uCgsQu92O4E7V8W1nAEZI4TJ35uJLSix/view?usp=drive_link) |
| FU-005 | **Make Site Private** | Configurar que el sitio sea privado asignando una contraseña medianamente segura.  
[Ver imagen](https://drive.google.com/file/d/1Xl2qr7UPIWH1VQWAnCh_DhnJk865oK15/view?usp=drive_link) | Configurar que el sitio sea privado asignando una contraseña completamente insegura "123".  
[Ver imagen](https://drive.google.com/file/d/1jPdRbNGLqM5u2-QvTqOrfU5GRsH3v1K4/view?usp=drive_link) |
| FU-006 | **Custom Branding** | Personalizar el logotipo y favicon del sitio con imágenes de alta calidad.  
[Ver imagen](https://drive.google.com/file/d/1ABCDEF1234567/view) | Subir imágenes corruptas o de dimensiones no permitidas como logotipo.  
[Ver imagen](https://drive.google.com/file/d/1GHIJKL8901234/view) |
| FU-007 | **Navigation Menu** | Agregar correctamente enlaces internos y externos en el menú de navegación.  
[Ver imagen](https://drive.google.com/file/d/1MNOPQR56789/view) | Incluir enlaces inválidos o inexistentes en el menú de navegación.  
[Ver imagen](https://drive.google.com/file/d/1STUVWX12345/view) |
| FU-008 | **Membership Settings** | Configurar membresías con niveles de acceso diferenciados.  
[Ver imagen](https://drive.google.com/file/d/1YZA1234567/view) | Crear niveles de membresía sin definir accesos específicos.  
[Ver imagen](https://drive.google.com/file/d/1BCDEF45678/view) |
| FU-009 | **Email Newsletter** | Configurar boletines informativos con una plantilla de diseño clara y contenido relevante.  
[Ver imagen](https://drive.google.com/file/d/1HIJKLM67890/view) | Enviar boletines con enlaces rotos o sin formato adecuado.  
[Ver imagen](https://drive.google.com/file/d/1NOPQRS67890/view) |
| FU-010 | **SEO Optimization** | Configurar las meta descripciones y etiquetas adecuadas para SEO.  
[Ver imagen](https://drive.google.com/file/d/1TUVWXYZ67890/view) | No agregar meta descripciones ni etiquetas SEO en las páginas principales.  
[Ver imagen](https://drive.google.com/file/d/1ABCDE123456/view) |
| FU-011 | **Integrations** | Conectar Ghost con herramientas externas como Google Analytics y Zapier.  
[Ver imagen](https://drive.google.com/file/d/1FGHIJKLMN123/view) | Intentar conectar servicios no soportados generando errores.  
[Ver imagen](https://drive.google.com/file/d/1OPQRSTUV456/view) |
| FU-012 | **Theme Customization** | Editar y aplicar correctamente un tema personalizado al blog.  
[Ver imagen](https://drive.google.com/file/d/1WXYZABCD789/view) | Subir un tema incompatible o con errores de código.  
[Ver imagen](https://drive.google.com/file/d/1CDEFGHIJ890/view) |
| FU-013 | **Multi-User Roles** | Asignar roles de administrador, editor y colaborador con permisos adecuados.  
[Ver imagen](https://drive.google.com/file/d/1KLMNOPQRSTUV/view) | Asignar permisos incorrectos a los roles, causando accesos indebidos.  
[Ver imagen](https://drive.google.com/file/d/1WXYZA456789/view) |
| FU-014 | **Backup & Restore** | Realizar copias de seguridad y restauraciones exitosas de contenido.  
[Ver imagen](https://drive.google.com/file/d/1ABCDEFGH1234/view) | Intentar restaurar una copia de seguridad corrupta o desactualizada.  
[Ver imagen](https://drive.google.com/file/d/1HIJKLMN78901/view) |
| FU-015 | **API Access** | Utilizar la API de Ghost para automatizar publicaciones de contenido.  
[Ver imagen](https://drive.google.com/file/d/1OPQRSTU12345/view) | Intentar acceder a la API sin credenciales adecuadas.  
[Ver imagen](https://drive.google.com/file/d/1VWXYZAB12345/view) |

---