# Administración y automatización de Linux

## Introducción

En esta actividad he desarrollado diferentes scripts en Bash para automatizar tareas de administración de un servidor Ubuntu Server. He trabajado con permisos, validación de parámetros, creación de usuarios, copias de seguridad y mantenimiento del sistema.

## Scripts desarrollados

### Bloque 1: Control de flujo

- **check_root.sh:** Comprueba si el usuario que ejecuta el script tiene permisos de superusuario (root).
- **check_space.sh:** Comprueba si un directorio existe y muestra el espacio que ocupa mediante `du -sh`.

### Bloque 2: Gestión de usuarios

- **crea_usuari.sh:** Crea un usuario nuevo y le asigna una contraseña, comprobando previamente si ya existe.
- **alta_massiva.sh:** Crea varios usuarios automáticamente leyendo sus datos desde un archivo de texto.

### Bloque 3: Automatización y mantenimiento

- **backup_servidor.sh:** Realiza copias de seguridad comprimidas de directorios, añadiendo la fecha y hora al nombre del archivo.
- **manteniment_sistema.sh:** Limpia archivos temporales, comprueba el espacio en disco y guarda los resultados en un archivo de registro. También permite programar su ejecución mediante cron.

## Ejecución

Primero, damos permisos de ejecución a los scripts:

```bash
chmod +x *.sh
```

Después, ejecutamos cada script según sus necesidades:

```bash
./check_root.sh
./check_space.sh /var/log
sudo ./crea_usuari.sh usuario contraseña
sudo ./alta_massiva.sh usuarios.txt
sudo ./backup_servidor.sh /etc /var/backups
sudo ./manteniment_sistema.sh
```

## Conclusión

Con esta actividad he aprendido a utilizar Bash para automatizar tareas de administración de Linux, gestionar usuarios, realizar copias de seguridad y programar tareas de mantenimiento. También he trabajado con variables, condiciones, funciones, bucles y registros del sistema.