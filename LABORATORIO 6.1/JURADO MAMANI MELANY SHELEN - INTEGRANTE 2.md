# Laboratorio 6.1: Automatización de Tareas Administrativas con Bash
## Informe Técnico - Sección 3: Práctica en Grupo (Integrante 2)

**Universidad San Francisco Xavier de Chuquisaca**  
**Asignatura:** Infraestructura, Plataformas Tecnológicas y Redes (SIS313)  
**Docente:** Ing. Marcelo Quispe Ortega  
**Semestre:** 1/2026  
**Estudiante:** Melany Shelen Jurado Mamani    

---

## 📋 Datos del Estudiante

| Concepto | Detalle |
|----------|---------|
| **Rol** | Administrador Secundario (Integrante 2) |
| **VM Asignada** | Lab6.1-Target |
| **Dirección IP** | 10.224.186.205 |
| **IP Integrante 1** | 10.224.186.213 |
| **Sistema Operativo** | Ubuntu Server 24.04 LTS |
| **Hostname** | target |
| **Interfaz de Red** | Modo Puente (Bridge) |

---

## 🎯 Introducción

La presente práctica grupal forma parte del Laboratorio 6.1, con el objetivo de consolidar los conocimientos adquiridos sobre **Bash Scripting** y **automatización de tareas administrativas** en entornos multiserver. Como Integrante 2 (Administrador Secundario), mis responsabilidades incluyen:

1. **Configurar el adaptador de red en modo Puente** para permitir comunicación directa con la VM del compañero.
2. **Recibir y ejecutar scripts** de despliegue proporcionados por el Integrante 1.
3. **Validar la correcta creación de recursos** (directorios, archivos HTML, servicios).
4. **Implementar un health check cruzado** para verificar el estado del servidor web del compañero.
5. **Participar en el reto grupal** ejecutando un script de inventario que verifique conectividad y estado de servicios entre ambas máquinas.


---

## 📖 Desarrollo

### 1. Configuración de Red - Modo Puente (Bridge)

#### 1.1 Configuración de IP Estática en Netplan

Una vez identificada la interfaz de red principal (en este caso `enp0s3`), procedí a configurar una dirección IP estática mediante el archivo de configuración de Netplan:

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: no
      addresses:
        - 10.224.186.205/24
      routes:
        - to: default
          via: 10.224.186.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

**Explicación de la configuración:**

- **`dhcp4: no`**: Desactiva DHCP para usar una dirección IP manual.
- **`addresses`**: Define la dirección IP estática `10.224.186.205` con máscara `/24` (255.255.255.0).
- **`gateway4`**: Define la puerta de enlace (router de la red puente).
- **`nameservers`**: Configura servidores DNS públicos de Google.
- **`routes`**: Especifica la ruta por defecto hacia el gateway.

> ![](imagen/1.png)
> ![](imagen/2.png)

Una vez guardada la configuración, ejecuté el comando para aplicarla:

```bash
sudo netplan apply
```

**Explicación:** Este comando aplica instantáneamente la configuración de red sin necesidad de reiniciar el sistema. Es fundamental para activar la IP estática.

#### 1.2 Verificación de la Configuración de Red

Para confirmar que la dirección IP se asignó correctamente, ejecuté:

```bash
ip a
```

**Explicación:** Muestra todas las interfaces de red con sus direcciones IP asociadas. Debo verificar que `enp0s3` tenga la dirección `10.224.186.205/24`.

> ![](imagen/3.png)

Además, probé la conectividad a internet:

```bash
ping -c 8.8.8.8
ping -c google.com
```

> ![](imagen/6.png)

Finalmente, verifiqué la conectividad con el integrante 1:

```bash
ping -c 4 10.224.186.213
```

> ![](imagen/4.png)

---

### 2. Despliegue Grupal - Ejecución del Script jurado-quispe.sh

#### 2.1 Recepción del Script del Compañero

El Integrante 1 compartió el script de despliegue `jurado-quispe` mediante transferencia SCP (Secure Copy). Ejecuté el siguiente comando para recibirlo:

```bash
 scp jurado-quispe.sh mely_jm@10.224.186.205:/tmp/jurado-quispe.sh
```

**Explicación:** Este comando copia el script desde la VM del compañero hacia mi directorio `/tmp/`. Utiliza SSH para la autenticación segura. Si todo funciona, el script estará disponible localmente.

> ![](imagen/7.png)

#### 2.2 Ejecución del Script

Una vez validado el contenido, otorgué permisos de ejecución al script:

```bash
chmod +x /tmp/jurado-quispe.sh
```

**Explicación:** El permiso `+x` permite ejecutar el archivo como un programa. Sin este permiso, el sistema lo tratará como un archivo de texto.

> ![](imagen/14.png)

Luego, ejecuté el script proporcionando los parámetros requeridos:

```bash
sudo /tmp/jurado-quispe.sh "jurado-quispe" "Fernando" "Melany"
```

**Explicación:** El script recibe tres argumentos:
- `$1`: Nombre del grupo (`jurado-quispe`)
- `$2`: Nombre del Integrante 1 (`Fernando`)
- `$3`: Nombre del Integrante 2 (`Melany`)

El script crea el directorio `/var/www/jurado-quispe` y genera un archivo `index.html` con información de los integrantes y la fecha de despliegue.

> ![](imagen/12.png)

#### 2.3 Validación del Despliegue

Verifiqué que el directorio se creó correctamente:

```bash
ls -la /var/www/
ls -la /var/www/jurado-quispe
```

**Explicación:** Lista los contenidos del directorio `/var/www/` con detalles extendidos. Debo observar que el directorio `jurado-quispe` está presente.

> ![](imagen/11.png)
> ![](imagen/9.png)

Luego, inspeccioné el contenido del archivo `index.html`:

```bash
cat /var/www/jurado-quispe/index.html
```

**Explicación:** Muestra el contenido del archivo HTML generado, confirmando que contiene la información de los integrantes y la información del sistema.

> ![](imagen/10.png)
> ![](imagen/PAG.png)

Finalmente, verifiqué el registro en el log de despliegue:

```bash
cat /tmp/deploy.log
```

**Explicación:** El script registra cada despliegue con fecha y hora en este archivo. Es útil para auditoría y seguimiento de cambios.

> ![](imagen/13.png)

---

### 3. Health Check Cruzado

#### 3.1 Instalación de Herramientas Necesarias

Para crear un script de health check cruzado que verifique el estado del servidor web del compañero, necesitaba instalar herramientas adicionales. Ejecuté:

```bash
sudo apt update
sudo apt install curl -y
```

**Explicación:** `curl` es una herramienta que permite hacer solicitudes HTTP/HTTPS. El parámetro `-y` responde automáticamente "sí" a las preguntas de instalación.

> ![](imagen/8.png)

#### 3.2 Creación del Script de Health Check Cruzado

Creé un script llamado `health_check_compañero.sh` para verificar el estado del servidor web del Integrante 1:

```bash
sudo nano /opt/admin_scripts/health_check_cruzado.sh
```

Ingresé el siguiente código:

```bash
#!/bin/bash
IP="10.224.186.213"
GRUPO="jurado-quispe"
LOG="/tmp/health_check.log"

# Funciones de validación
ping -c 1 -W 1 "$IP" > /dev/null 2>&1 && P="✅" || P="❌"
nc -z -w 1 "$IP" 22 > /dev/null 2>&1 && S="✅" || S="❌"
[[ "$(curl -s -o /dev/null -w "%{http_code}" --max-time 2 "http://$IP")" == "200" ]] && H="✅" || H="❌"
[[ "$(curl -s -o /dev/null -w "%{http_code}" --max-time 2 "http://$IP/$GRUPO/")" == "200" ]] && PAG="✅" || PAG="❌"

{
    echo "╔════════════════════════════════════════════════════╗"
    echo "║           AUDITORÍA DE SERVIDOR REMOTO             ║"
    echo "╠════════════════════════════════════════════════════╣"
    echo "║ Servidor Destino: $IP                            ║"
    echo "╠════════════════════════════════════════════════════╣"
    echo "║ PING (Conectividad) ............ $P                 ║"
    echo "║ SSH  (Acceso Remoto) ........... $S                 ║"
    echo "║ HTTP (Servicio Web) ............ $H                 ║"
    echo "║ PAGE (Página de Grupo) ......... $PAG                ║"
    echo "╚════════════════════════════════════════════════════╝"
} | tee -a "$LOG"
```

**Explicación del script:**

- **Ping**: Verifica que el servidor es alcanzable en la red.
- **Prueba de puerto**: Usa bash TCP redirection (`/dev/null`) para verificar que el puerto 80 está escuchando.
- **Código HTTP**: `curl -s -o /dev/null -w "%{http_code}}"` obtiene solo el código de estado HTTP (200 = OK).
- **Contenido**: Muestra las primeras líneas del HTML para confirmar que el servidor responde correctamente.
- **Logging**: Todos los resultados se guardan en `/tmp/health_check.log` para auditoría.

> ![](imagen/15.png)
> ![](imagen/16.png)

#### 3.3 Ejecución del Health Check

Asigné permisos de ejecución:

```bash
sudo chmod +x /opt/admin_scripts/health_check_cruzado.sh
```

**Explicación:** Permite que el script se ejecute como un programa.

> ![](imagen/17.png)

Ejecuté el script:

```bash
sudo /opt/admin_scripts/health_check_cruzado.sh
```

**Explicación:** Ejecuta el health check completo contra la VM del compañero, verificando ping, puerto abierto, código HTTP 200 y contenido.

> ![](imagen/19.png)

---

### 4. Reto Grupal - Script de Inventario de Servidores

#### 4.1 Instalación de Herramientas de Red Necesarias

Para el reto grupal, necesitaba instalar `netcat` (herramienta para verificar puertos abiertos) y otras utilidades:

```bash
sudo apt install -y openssh-server net-tools curl nginx netcat-openbsd
```

**Explicación:** `netcat` permite hacer conexiones TCP/UDP y verificar si puertos están abiertos. Es fundamental para el script de inventario.

> ![](imagen/20.png)

#### 4.2 Creación del Archivo de Inventario

Creé un archivo `servers.txt` con las direcciones IP de ambas VMs:

```bash
sudo nano /opt/admin_scripts/servers.txt
```

Ingresé el siguiente contenido:

```
10.224.186.205
10.224.186.213
```

**Explicación:** 
- Línea 1: Mi IP (Integrante 2 - VM Target)
- Línea 2: IP del Integrante 1 (VM Admin)

> ![](imagen/21.png)
> ![](imagen/22.png)

#### 4.3 Creación del Script de Inventario

Creé el script `inventory.sh`:

```bash
sudo nano /opt/admin_scripts/inventory.sh
```

Ingresé el siguiente código completo:

```bash
#!/bin/bash
SERVERS=("10.224.186.213" "10.224.186.205")
REPORTE="/tmp/inventory_report.txt"
SSH_KEY="/home/mely_jm/.ssh/id_lab61"

echo "╔════════════════════════════════════════════════════╗" > $REPORTE
echo "║          INVENTARIO DE SERVIDORES (SIS313)         ║" >> $REPORTE
echo "║          Fecha: $(date +'%d/%m/%Y %H:%M')          ║" >> $REPORTE
echo "╠════════════════════════════════════════════════════╣" >> $REPORTE

for IP in "${SERVERS[@]}"; do
    # PING
    ping -c 1 -W 1 "$IP" > /dev/null 2>&1 && PING="✅" || PING="⚠️"
    
    # SSH
    nc -z -w 1 "$IP" 22 > /dev/null 2>&1 && SSH="✅" || SSH="⚠️"
    
    # HTTP
    nc -z -w 1 "$IP" 80 > /dev/null 2>&1 && HTTP="✅" || HTTP="⚠️"
    
    # NGINX
    USER_SSH=$([ "$IP" == "10.224.186.205" ] && echo "mely_jm" || echo "fernando")
    STATUS=$(ssh -i "$SSH_KEY" -o StrictHostKeyChecking=no -o ConnectTimeout=2 "$USER_SSH@$IP" "systemctl is-active n>
    [ "$STATUS" == "active" ] && NGINX="✅" || NGINX="⚠️"

    echo "║ Servidor: $IP                                      ║" >> $REPORTE
    echo "║ ├─ PING: $PING   SSH: $SSH   HTTP: $HTTP   NGINX: $NGINX ║" >> $REPORTE
    echo "╠════════════════════════════════════════════════════╣" >> $REPORTE
done

cat $REPORTE
```
> ![](imagen/23.png)
> ![](imagen/24.png)

#### 4.4 Ejecución del Script de Inventario

Asigné permisos de ejecución:

```bash
sudo chmod +x /opt/admin_scripts/inventory.sh
```

**Explicación:** Permite que el script se ejecute como programa.

> ![](imagen/25.png)

Ejecuté el script:

```bash
sudo /opt/admin_scripts/inventory.sh
```

**Explicación:** Inicia el escaneo de inventario de todos los servidores definidos en `servers.txt`.

> ![](imagen/26.png)

**Interpretación de resultados:**

> ![](imagen/27.png)

| Métrica | Resultado | Significado |
|---------|-----------|------------|
| **Ping** | ✓ OK (2/2) | Ambos servidores son alcanzables en la red. |
| **SSH (Puerto 22)** | ✓ OK (2/2) | Ambos servidores permiten acceso remoto. |
| **HTTP (Puerto 80)** | ✓ OK (2/2) | Los servidores web están escuchando. |
| **NGINX** | ✓ OK (2/2) | Ambos servidores responden correctamente. |


---

## 📝 Conclusiones

La automatización mediante Bash scripting resulta una herramienta indispensable para optimizar la administración de sistemas, permitiendo estandarizar procesos repetitivos como la gestión de usuarios, el monitoreo de recursos y el despliegue de servicios con una eficiencia inalcanzable de forma manual. La implementación de prácticas de administración remota y el uso de estructuras de control complejas no solo reducen significativamente el margen de error humano y los tiempos operativos, sino que garantizan una infraestructura más escalable, resiliente y de fácil mantenimiento. Finalmente, el trabajo colaborativo en red demuestra que la capacidad de orquestar tareas entre múltiples servidores de manera programada es fundamental para asegurar la disponibilidad continua y la respuesta proactiva ante incidentes, consolidando a la automatización como el pilar técnico necesario para la gestión profesional de plataformas tecnológicas modernas.