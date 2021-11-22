## Lint
En cuanto a las micro-optimizaciones se realizaron los siguientes cambios utilizando la herramienta Lint:
### Recursos no utilizados
Se eliminaron los siguientes recursos no utilizados para disminuir el tamaño del apk:
- Color purple y teal no utilizados
- Archivo de dimensiones no utilizados
- Icono de album en color negro
- Icono de coleccionistas en color negro
- Icono dashboard
- Icono de Notificaciones
- Fotos de placeholder del Sprint 1 (Foto metallica y pink floyd)
- Strings de la plantilla de creación no utilizadas

### Recursos obsoletos que no aplican
- La versión mínima soportada es 21, por lo cual las carpetas especificadas para la versión 8 son obsoletos y se pueden eliminar

### Layouts innecesarios
- Se elimina el padre de un layout de album fragment que es innecesario
- Se elimina el padre de un layout de artist fragment que es innecesario
- Se elimina el padre de un layout de collector fragment que es innecesario

### Hardcoded Strings
- Se eliminan las string Hardcodeadas y se incluyen en el archivo strings.xml