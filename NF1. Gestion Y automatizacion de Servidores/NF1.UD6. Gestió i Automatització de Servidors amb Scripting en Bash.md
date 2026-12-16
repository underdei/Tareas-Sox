# Scripts en Linux

## Actividad 1: Root o usuario normal

**Requisitos:**
1. Comprueba si el script se ejecuta como superusuario (root, UID = 0) utilizando $(id -u).
2. Si no se ejecuta como root, muestra por pantalla: "Error: Este script requiere privilegios de superusuario." y finaliza con el código de retorno 1.
3. Si se ejecuta como root, muestra por pantalla el usuario actual y el directorio de trabajo $PWD, y finaliza con el código de retorno 0.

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


### 1.1: Tamaño del archivo

**Requisitos:**
1. Comprueba si se ha introducido un argumento $#. Si no, muestra por pantalla: "Error: Es necesario indicar un directorio." y finaliza con el código de retorno 1.
2. Comprueba si el argumento es un directorio existente -d. Si no, muestra por pantalla: "Error: El directorio indicado no existe." y finaliza con el código de retorno 2.
3. Si todo es correcto, calcula el espacio ocupado por el directorio con el comando du -sh [directorio] y muestra por pantalla: "El espacio ocupado por el directorio [directorio] es de [espacio] bytes." y finaliza con el código de retorno 0.

### Solucion

``` bash
#!/bin/bash
# Vemos hay 0 argumentos incluidos con el comando
if [ "$#" -eq 0 ]; then
# Si es asi pedimos que se especifique un argumento y salimos con exit 1
        echo "Error: Cal indicar un directori"
        exit 1
fi
# Miramos que el primer argumento exista con -d
if [ ! -d "$1" ]; then
# Si no existe avisar que no existe y salir con exit 2
        echo "Error: El directori indicat no existeix."
        exit 2
fi
# Mostrar el nombre del directorio y su espacio con du -sh "$1" (directorio)
echo "El espacio ocupado por el directorio $1 es"
du -sh "$1"
exit 0
```

### ¿Salidas posibles?


- Salida sin especificar argumentos

![1](img/12UNO.png)

- Salida con un argumento erroneo

![1](img/12DOS.png)

- Salida con todo correcto

![1](img/12TRES.png)


## Actividad 2

**Requisitos:**
1. Comprueba que el script se ejecute como root. Si no es así, muestra un mensaje y finaliza con el código de retorno 1.
2. Valida que se hayan recibido exactamente 2 argumentos ($# -ne 2). En caso contrario, muestra el mensaje "Uso: ./crea_usuari.sh [usuario] [contraseña]" y finaliza con el código 2.
3. Comprueba si el usuario ya existe en el sistema, redirigiendo toda la salida y los errores a /dev/null: id "$1" &>/dev/null.
4. Si el usuario ya existe, muestra "El usuario [usuario] ya existe en el sistema." y finaliza con el código 3.
5. Si el usuario no existe:
- Crea el usuario con useradd -m -s /bin/bash "$1".
- Asigna la contraseña mediante una tubería (pipe) con echo "$1:$2" | chpasswd.
- Muestra el mensaje "Usuario [usuario] creado correctamente." y finaliza con el código 0.

### Solucion

``` bash
#!/bin/bash

# Vemos que el id sea distinto al del root
if [[ "$(id -u)" -ne 0 ]]; then
# Si es asi terminar con salida 1
        echo "Error error chabalin te falta el root"
        exit 1
fi

# Veremos que el total de parametros agregados con el comando sean 2
if [ "$#" -ne 2 ]; then
# Si no es asi explicaremos el correcto uso del comando y salida 2
        echo "Uso correcto: ./crea_usuari.sh <usuari> <contraseña>"
        exit 2
fi

# Verificamos que el id del usuario del parametro 1 se encuentre dentro de /dev/null
if id "$1" &>/dev/null; then
# Si es asi salimos con salida 3 ya que no necesitas crear uno que ya existe
        echo "el usuario $1 ya existe en el sistema"
        exit 3
fi

# Si todo se hizo como debia que se cree un usuario con el nombre del parametro 1
useradd -m -s /bin/bash "$1"
# Que el parametro 2 sea la contraseña del usuario
echo "$1:$2" | chpasswd
# Aviso de que todo salio bien y salida 0
echo "El usuario $1 fue creado correctamente"
exit 0
```

### ¿Salidas posibles?

- Salida sin ser root

![1](img/2uno.png)

- Salida sin usar bien el comando

![1](img/2dos.png)

- Salida de intento de crear usuario ya existente

![1](img/2tres.png)

- Salida con todo correcto creado el usuario con su contraseña

![1](img/2cuatro.png)
