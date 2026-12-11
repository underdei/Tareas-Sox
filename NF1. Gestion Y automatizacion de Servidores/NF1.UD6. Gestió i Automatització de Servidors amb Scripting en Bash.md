# Guia Bloque 1: Script Basico y control de flujo 

## Actividad 1: Root o usuario normal

**Este comando al ejecutarlo pregunta si el usuario que esta ejecutandolo es root o no, en caso de que no sea root mostraria error y en caso de que si sea root mostraria el nombre de usuario y el directorio actual.**

### Solucion

``` bash
#  Preguntamos si el id del usuario es equivalente a 0
if [ "$(id -u)" -eq 0 ]; then
# Mostrar nombre de usuario.
        whoami
# Mostrar directorio actual.
        pwd
# Salida sin problemas.
        exit 0
# Si no se cumple el if.
else
# Printear error y salir como error.
        echo "Error: Aquest script requereix privilegis de superusuari."
        exit 1
fi
```

### ¿Salidas posibles?

- Salida como root

![1](img/1root.png)

- Salida como usuario

![2](img/1usuari.png)