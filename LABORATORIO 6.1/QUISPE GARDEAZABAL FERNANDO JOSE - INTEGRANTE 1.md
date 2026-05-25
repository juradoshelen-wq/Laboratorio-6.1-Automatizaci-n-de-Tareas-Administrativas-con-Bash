# Informe de Laboratorio 6.1 — Sección 3: Práctica en Grupo
## Rol: Administrador Principal (Integrante 1)

**Universidad San Francisco Xavier de Chuquisaca**
**Asignatura:** Infraestructura, Plataformas Tecnológicas y Redes (SIS313)
**Docente:** Ing. Marcelo Quispe Ortega
**Semestre:** 1/2026

**Estudiante:** Fernando
**IP asignada:** `10.224.186.213`
**IP del compañero (Mely_JM):** `10.224.186.205`

---

## 1. Configuración de la VM en Modo Puente

Se cambió el adaptador de red de la VM a **Adaptador Puente (Bridge)** en VirtualBox para que la máquina obtenga una IP dentro de la red local real y pueda comunicarse directamente con la VM del compañero.

Se verificó la IP asignada:

```bash
ip a
```

**¿Qué hace?** Muestra todas las interfaces de red activas y sus direcciones IP. Se confirmó que la VM obtuvo la IP `10.224.186.213`.

> ![Captura: salida de `ip a` mostrando la IP 10.224.186.213](Imagen/Imagen2.png)

Se verificó la conectividad con la VM de Mely_JM:

```bash
ping -c 3 10.224.186.205
```

**¿Qué hace?** Envía 3 paquetes ICMP hacia la IP del compañero para confirmar que ambas máquinas se comunican correctamente en la red.

> ![Captura: salida del ping con 3 paquetes enviados y 0% de pérdida](Imagen/Imagen1.png)

---

## 2. Creación del Script `jurado-quispe.sh`

Se creó el script de despliegue personalizado con el nombre del grupo:

```bash
sudo nano /opt/admin_scripts/jurado-quispe.sh
```
>![lab62](Imagen/Imagen4.png)
**Contenido del script:**

```bash
#!/bin/bash
# Script de despliegue personalizado - Grupo Jurado-Quispe

GRUPO=$1
INTEGRANTE1=$2
INTEGRANTE2=$3
DIR="/var/www/$GRUPO"

# Validar que se pasaron los argumentos necesarios
if [ -z "$GRUPO" ]; then
    echo "Uso: $0 <nombre_grupo> <integrante1> <integrante2>"
    exit 1
fi

# Crear el directorio para el grupo
sudo mkdir -p "$DIR"
echo "[OK] Directorio $DIR creado."

# Generar la página HTML con los nombres de los integrantes
sudo bash -c "cat > $DIR/index.html << EOF
<!DOCTYPE html>
<html>
<head><meta charset='UTF-8'><title>Grupo $GRUPO</title></head>
<body>
  <h1>Grupo: $GRUPO</h1>
  <p><strong>Integrante 1:</strong> $INTEGRANTE1</p>
  <p><strong>Integrante 2:</strong> $INTEGRANTE2</p>
  <p><em>Despliegue automatizado con Bash - SIS313</em></p>
</body>
</html>
EOF"

echo "[OK] Página index.html generada en $DIR."

# Registrar la acción en el log
echo "$(date '+%Y-%m-%d %H:%M:%S'): Deploy del grupo '$GRUPO' completado por $USER." | sudo tee -a /tmp/deploy.log

echo "[OK] Acción registrada en /tmp/deploy.log."
echo "--- Despliegue finalizado ---"
```
>![lab62](Imagen/Imagen3.png)

### Explicación del script

| Elemento | Descripción |
|---|---|
| `$1`, `$2`, `$3` | Argumentos posicionales: nombre del grupo e integrantes, pasados al ejecutar el script |
| `[ -z "$GRUPO" ]` | Verifica si el primer argumento está vacío; si lo está, muestra el uso correcto y termina |
| `mkdir -p` | Crea el directorio destino sin error si ya existe; crea subdirectorios intermedios de ser necesario |
| `cat > archivo << EOF` | Heredoc: escribe un bloque de texto multilínea directamente en un archivo |
| `tee -a` | Escribe en pantalla y al mismo tiempo añade la línea al archivo de log |
| `$(date '+%Y-%m-%d %H:%M:%S')` | Sustituye la fecha y hora actual en el momento de ejecución |

---

## 3. Ejecución y Verificación Local

Se otorgaron permisos de ejecución al script:

```bash
sudo chmod +x /opt/admin_scripts/jurado-quispe.sh
```
>![lab62](Imagen/Imagen5.png)

**¿Qué hace?** Agrega el bit de ejecución al script para que pueda correr directamente.

Se ejecutó el script con los datos del grupo:

```bash
sudo /opt/admin_scripts/jurado-quispe.sh "jurado-quispe" "Fernando" "Mely_JM"
```

**¿Qué hace?** Llama al script pasando tres argumentos: el nombre del grupo, el primer integrante y el segundo integrante.

> ![Captura: salida del script mostrando los mensajes [OK] de cada paso](Imagen/Imagen6.png)

Se verificó que el archivo HTML se generó correctamente:

```bash
cat /var/www/jurado-quispe/index.html
```

**¿Qué hace?** Muestra el contenido del archivo HTML creado para confirmar que los nombres y la estructura son correctos.

> ![Captura: contenido del index.html con el nombre del grupo e integrantes](Imagen/Imagen8.png)

Se revisó el log de despliegue:

```bash
cat /tmp/deploy.log
```

**¿Qué hace?** Muestra el registro de la acción con la fecha, hora y usuario que ejecutó el deploy.

> ![Captura: contenido del deploy.log con la entrada registrada](Imagen/Imagen7.png)

---

## 4. Transferencia del Script a Mely_JM

Se copió el script a la VM del compañero usando `scp`:

```bash
scp /opt/admin_scripts/jurado-quispe.sh mely_jm@10.224.186.205:/tmp/
```

**¿Qué hace?** `scp` (Secure Copy Protocol) transfiere el archivo de forma segura a través de SSH. El archivo queda disponible en `/tmp/` de la VM de Mely_JM para que pueda ejecutarlo.

> ![Captura: salida del comando scp confirmando la transferencia exitosa](Imagen/Imagen9.png)

---

## 5. Verificación Remota del Despliegue

Una vez que Mely_JM ejecutó el script en su VM, se verificó desde la VM de Fernando que el servidor web del compañero respondía correctamente:

```bash
curl http://10.224.186.205/jurado-quispe/index.html
```

**¿Qué hace?** Realiza una petición HTTP al servidor web de Mely_JM y muestra el contenido de la página desplegada, confirmando que el script funcionó correctamente también en la VM del compañero.

> ![Captura: respuesta de curl mostrando el HTML con los datos del grupo desde la IP de Mely_JM](Imagen/Imagen10.png)

---

## Conclusiones

- El script `jurado-quispe.sh` demostró que es posible **automatizar un despliegue web completo** (creación de directorio, generación de HTML y registro en log) con un único comando parametrizado.
- El uso de **argumentos posicionales** hace al script reutilizable para cualquier grupo sin modificar el código.
- La transferencia con `scp` permitió compartir el script de forma segura y ejecutarlo en un entorno diferente sin adaptaciones, lo que valida su **portabilidad**.
- La verificación remota con `curl` confirmó que la automatización produce resultados consistentes independientemente de en qué VM se ejecute.
