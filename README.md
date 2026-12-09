# HIGH PERFORMANCE COMPUTING FACULTAD DE NEGOCIOS Y TECNOLOGÍAS

## Propósito de este Proyecto
El objetivo de este experimento es realizar un Clúster homogéneo de supercomputación con 30 iMac M4 con las herramientas Objective-C++, Metal y OpenMPI. Este Clúster tendrá como nombre HPC-FNT.

### ¿Qué es un Clúster?
Un Clúster es un conjunto de computadoras o servidores independientes (llamados nodos) conectados entre sí a través de una red rápida para trabajar como si fueran una sola máquina mucho más potente y confiable.

### Componentes Básicos de un Clúster
  - Nodo Maestro: coordina el trabajo, asigna tareas y administra los recursos.
  - Nodos de Cómputo: son los equipos que ejecutan el trabajo pesado.
  - Red de Conexión: la red local con direcciones IP fijas o reservadas que permite que todos los nodos se comuniquen entre sí sin conflictos.

### ¿Cuál es el propósito de realizar un Clúster con los treinta equipos iMac?
El objetivo del clúster es aprovechar todas las CPUs y GPUs de los treinta chips M4 de las computadoras ejecutando programas en paralelo y utilizando la potencia individual de cada computadora al máximo.

Una vez comprobado el funcionamiento del Clúster, podemos realizar diversas actividades, dividiendo el procesamiento para completar las tareas en un tiempo menor. A continuación, se dan ejemplos de qué se puede realizar a través de un Clúster.
1. Entrenamientos de inteligencia artificial
2. Renderizado 3D
3. Simulaciones científicas


## 1. Arquitectura de Red General
En el laboratorio de iMacs de la Facultad de Negocios y Tecnologías hay treinta equipos Mac con chips M4. Para realizar el experimento, el primer paso es definir la arquitectura de red que tendrá el clúster, definiendo las IP para cada uno de los nodos del clúster y definiendo el rol de cada computadora. Se debe establecer un equipo de cómputo como el Nodo Maestro y al resto como Nodos de Cómputo.

Para poder realizar PING entre los equipos de cómputo, se les ha asignado una dirección IP fija a cada uno de ellos a partir de su etiqueta. A continuación, se presenta la tabla general de las direcciones IP de las computadoras y el rol de cada una dentro del Clúster.

| MAC | NOMBRE | IP (RESERVADA/ESTÁTICA) | ROL DENTRO DEL CLÚSTER|
| :--- | :--- | :--- | :--- |
| xx:xx:xx:xx:xx:xx | FNT_ORID01 | 192.168.1.191 | Nodo  Maestro|
| xx:xx:xx:xx:xx:xx | FNT_ORID02 | 192.168.1.192 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID03 | 192.168.1.193 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID04 | 192.168.1.194 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID05 | 192.168.1.195 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID06 | 192.168.1.196 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID07 | 192.168.1.197 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID08 | 192.168.1.198 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID09 | 192.168.1.199 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID10 | 192.168.1.200 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID11 | 192.168.1.201 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID12 | 192.168.1.202 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID13 | 192.168.1.203 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID14 | 192.168.1.204 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID15 | 192.168.1.205 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID16 | 192.168.1.206 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID17 | 192.168.1.207 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID18 | 192.168.1.208 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID19 | 192.168.1.209 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID20 | 192.168.1.210 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID21 | 192.168.1.211 | Nodo de Cómputo| 
| xx:xx:xx:xx:xx:xx | FNT_ORID22 | 192.168.1.212 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID23 | 192.168.1.213 | Nodo de Cómputo| 
| xx:xx:xx:xx:xx:xx | FNT_ORID24 | 192.168.1.214 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID25 | 192.168.1.215 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID26 | 192.168.1.216 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID27 | 192.168.1.217 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID28 | 192.168.1.218 | Nodo de Cómputo|
| xx:xx:xx:xx:xx:xx | FNT_ORID29 | 192.168.1.219 | Nodo de Cómputo| 
| xx:xx:xx:xx:xx:xx | FNT_ORID30 | 192.168.1.220 | Nodo de Cómputo|

Nota: Los valores de las direcciones IP y MAC son genéricos, no son los valores reales dentro del laboratorio de cómputo de la Facultad de Negocios y Tecnologías.

## 2. Definición de las Pruebas que se llevarán a cabo
Debido a la compatibilidad de los chip M4 con las pruebas LINPACK llevaremos las pruebas indicadas en la tabla que se muestra a continuación.

BENCHMARK | FP32 | FP64 |
| :--- | :--- | :--- |
| CPU M4 | SÍ | SÍ |
| GPU METAL | SÍ | NO NATIVO EN MPS | 
| CPU + GPU | SÍ | NO EN ESTA VERSIÓN | 

Donde: Las pruebas FP32 y FP64 son benchmarks que miden la capacidad de cálculo de punto flotante (operaciones con decimales) de un CPU o GPU utilizando distintos niveles de precisión numérica.

Dada la compatibilidad actual con los chips Apple Silicon M4, no se podrá ejecutuar la prueba de GPU con Metal ni combinando CPU + GPU en FP64, sin embargo, en este experimento se llevarán a cabo las demás pruebas.

## 3. Configuración del Sistema Operativo (macOS)

Para garantizar la disponibilidad continua de los 30 nodos durante ejecuciones largas, se ajustaron las siguientes políticas en **System Settings** en cada iMac:
* **General → Sharing:**
  * **Remote Login (SSH):** Obligatorio para que OpenMPI lance y coordine procesos de forma remota.
  * **File Sharing:** Habilitado para facilitar la transferencia administrativa de archivos y resultados en la red local.
* **Energy:**
  * **Prevent automatic sleeping when the display is off:** Evita que los nodos entren en suspensión durante el cálculo distribuido (lo que provocaría *timeouts* y caídas del comunicador MPI).
  * **Wake for network access:** Permite reactivar nodos inactivos mediante tráfico de red antes de lanzar una prueba.
* **Network → Wifi:**
  * **Wi-Fi :** Desactivada, inhabilita la interfaz inalámbrica para forzar que todo el tráfico SSH y de OpenMPI viaje exclusivamente por la interfaz cableada (Ethernet), evitando cuellos de botella por latencia inalámbrica o conflictos de enrutamiento entre interfaces.

## 4. Configuración de Acceso SSH sin Contraseña

OpenMPI y los scripts de despliegue requieren ejecutar procesos remotos de forma no interactiva. Desde el **Nodo Maestro** (`FNT_ORID01`), genera un par de llaves criptográficas y distribuye la llave pública a los 29 nodos de cómputo:

```bash
# 1. Generar llave en el Nodo Maestro
ssh-keygen -t ed25519

# 2. Copiar la llave pública a los 29 nodos de cómputo
KEY="$HOME/.ssh/id_ed25519.pub"
[ -f "$KEY" ] || { echo "No se encontró el archivo: $KEY"; exit 1; }

printf "Contraseña de los nodos: " && IFS= read -rs PASS && echo
for i in {2..30}; do
  user=$(printf "fnt_orid%02d" "$i")
  ip="192.168.1.$((190 + i))"
  echo "=== Copiando llave a $user@$ip ==="
  KEY="$KEY" PASS="$PASS" expect -c '
    set timeout 18
    spawn ssh-copy-id -i $env(KEY) -o ConnectTimeout=15 -o StrictHostKeyChecking=accept-new '"$user@$ip"'
    expect {
      "assword:" { send "$env(PASS)\r"; exp_continue }
      eof
    }
  '
done
unset PASS

# 3. Verificar acceso directo sin contraseña (ejemplo con el nodo 30)
ssh fnt_orid30@192.168.1.220 hostname
```
 
## 5. Instalación de las Dependencias en las iMac
Para que el clúster funcione correctamente, se deben instalar los programas y dependencias necesarias. Para ello, en este experimento se utilizarán las siguientes herramientas que deberán ser instaladas en las 30 iMac:

| HERRAMIENTA | FUNCIÓN DENTRO DEL CLÚSTER | COMANDO DE INSTALACIÓN |
| :--- | :--- | :--- |
| XCODE | Provee los compiladores, encabezados del sistema y herramientas necesarias para compilar LINPACK y librerías nativas para el chip M4. | `xcode-select --install` |
| OPEN-MPI | Permite que las treinta Mac trabajen como una sola máquina, distribuyendo tareas y sincronizando resultados por red. | `brew install open-mpi` |
| OPEN-BLAS | Ejecuta las operaciones de álgebra lineal y multiplicación de matrices que mide LINPACK en cada nodo. | `brew install openblas` |

### Sincronización del entorno y ejecutables mediante Git y SSH
Para evitar configurar el proyecto manualmente equipo por equipo, se compila y valida todo primero en el **Nodo Maestro** y se sube a este repositorio. Posteriormente, aprovechando la conexión **SSH** (configurada en el paso anterior), se clona el proyecto en `/opt/hpc_fnt` en los 29 nodos de cómputo y se gestionan las actualizaciones de forma remota.

**1. Despliegue inicial (crear carpeta, clonar y asignar permisos en los 29 nodos):**
Primero, crea el directorio y clona el repositorio en el **Nodo Maestro** (`FNT_ORID01`) asignándolo a tu usuario para poder compilar y editar `HPL.dat` sin `sudo`:
```bash
sudo mkdir -p /opt/hpc_fnt
sudo chown -R $USER /opt/hpc_fnt
git clone https://github.com/SAmark89p13/hpc_fnt.git /opt/hpc_fnt
```

Después, despliega automáticamente en los 29 nodos de cómputo:
```bash
printf "Contraseña sudo de los nodos: " && IFS= read -rs PASS && echo
for i in {2..30}; do
  user=$(printf "fnt_orid%02d" "$i")
  ip="192.168.1.$((190 + i))"
  echo "=== Clonando en $user ($ip) ==="
  printf '%s\n' "$PASS" | ssh -i "$HOME/.ssh/id_ed25519" \
    -o BatchMode=yes -o ConnectTimeout=5 -o StrictHostKeyChecking=accept-new "$user@$ip" \
    "sudo -S -p '' sh -c 'mkdir -p /opt && cd /opt && if [ -d hpc_fnt/.git ]; then echo YA_EXISTE; else GIT_TERMINAL_PROMPT=0 git clone https://github.com/SAmark89p13/hpc_fnt.git && chown -R $user /opt/hpc_fnt && echo CLONADO_OK; fi'" \
    || echo "ERROR o SIN CONEXIÓN en $user ($ip)"
done
unset PASS
```

**2. Actualizaciones posteriores (sincronizar cambios con `git pull`):**
Cada vez que se modifiquen `HPL.dat`, scripts o código en el repositorio, se sincronizan los 29 nodos de cómputo:
```bash
printf "Contraseña sudo de los nodos: " && IFS= read -rs PASS && echo
for i in {2..30}; do
  user=$(printf "fnt_orid%02d" "$i")
  ip="192.168.1.$((190 + i))"
  echo "=== Actualizando $user ($ip) ==="
  printf '%s\n' "$PASS" | ssh -i "$HOME/.ssh/id_ed25519" \
    -o BatchMode=yes -o ConnectTimeout=5 -o StrictHostKeyChecking=accept-new "$user@$ip" \
    "sudo -S -p '' env GIT_TERMINAL_PROMPT=0 git -C /opt/hpc_fnt -c safe.directory=/opt/hpc_fnt pull origin main" \
    || echo "ERROR o SIN CONEXIÓN en $user ($ip)"
done
unset PASS
```

**3. Verificación de sincronización en todo el clúster:**
Antes de lanzar una prueba de OpenMPI o LINPACK, se confirma que los 29 nodos estén en línea y apuntando exactamente al mismo *commit* (`HEAD`):
```bash
for i in {2..30}; do
  user=$(printf "fnt_orid%02d" "$i")
  ip="192.168.1.$((190 + i))"
  ssh -i "$HOME/.ssh/id_ed25519" -o BatchMode=yes -o ConnectTimeout=3 "$user@$ip" \
    "echo -n '$user ($ip): '; git -C /opt/hpc_fnt -c safe.directory=/opt/hpc_fnt rev-parse --short HEAD" \
    2>/dev/null || echo "$user ($ip): SIN CONEXIÓN"
done
```


Esto garantiza que OpenMPI encuentre los binarios, scripts y archivos de configuración en la misma ubicación en toda la red sin necesidad de montar NFS, manteniendo el clúster sincronizado con un solo comando.

### Justificación del uso de `/opt/`
1. **Restricciones de escritura en `/home`:** En macOS, `/home` está reservado por el sistema (`autofs`) y carece de permisos de escritura; los perfiles residen en `/Users/` y en equipos de laboratorio suelen tener restricciones o restauración al cierre de sesión.
2. **Estándar de jerarquía UNIX:** `/opt/` está designado para paquetes, configuraciones y software adicional independiente del sistema operativo base y de cuentas individuales.
3. **Consistencia de rutas en ejecución distribuida:** OpenMPI requiere rutas absolutas idénticas en los 30 nodos para localizar ejecutables y archivos sin depender del usuario local de cada iMac.

### Verificación del archivo `hosts`

Al clonar el repositorio, el archivo `hosts` queda ubicado en `/opt/hpc_fnt/mirror/hosts`. Verifica en el **Nodo Maestro** que contenga las IPs correspondientes y los `slots` asignados (`slots=1` lanza un proceso MPI por iMac, reservando los núcleos internos para OpenBLAS):
```text
FNT_ORID01@192.168.1.191 slots=1
FNT_ORID02@192.168.1.192 slots=1
...
FNT_ORID30@192.168.1.220 slots=1
```


## 6. Pruebas sobre OpenMPI

Antes de lanzar el *benchmark* de LINPACK, se valida de forma incremental que el entorno de OpenMPI, la autenticación SSH y la red Ethernet operan correctamente. Ubícate en el directorio donde reside el binario `mpi_test` (si aún no está compilado, ejecuta `mpicc mpi_test.c -o mpi_test`):

```bash
cd /opt/hpc_fnt/mirror
```

### 1. Validación local del entorno MPI (1 nodo)

Comprueba que el *runtime* de OpenMPI inicializa y ejecuta un binario MPI en una sola iMac sin involucrar la red:

```bash
mpirun -np 1 ./mpi_test
```

*Criterio de éxito:* El proceso `0` imprime el *hostname* local y finaliza sin errores. Una vez validado, avanza al siguiente paso.

### 2. Validación de comunicación entre nodos (2 nodos)

Verifica la autenticación SSH sin contraseña, el enrutamiento por Ethernet y la consistencia de rutas entre el Nodo Maestro y un Nodo de Cómputo:

```bash
mpirun -np 2 --hostfile /opt/hpc_fnt/mirror/hosts --map-by ppr:1:node ./mpi_test
```

*Criterio de éxito:* Se reportan dos procesos (`0` y `1`) ejecutándose en dos *hostnames* distintos.

### 3. Validación de conectividad en el clúster completo (30 nodos)

Confirma que el Nodo Maestro coordina simultáneamente los 30 equipos y que ningún nodo presenta bloqueos de red o permisos:

```bash
mpirun -np 30 --hostfile /opt/hpc_fnt/mirror/hosts --map-by ppr:1:node ./mpi_test
```

*Criterio de éxito:* 30 líneas de salida (procesos `0` a `29`) confirmando un proceso activo en cada iMac del laboratorio.

## 7. Configuración y Ejecución de HPL (LINPACK)

Antes de editar parámetros o lanzar el *benchmark*, ubícate en el directorio de pruebas donde residen el binario `xhpl` y el archivo de configuración `HPL.dat`:

```bash
cd /opt/hpc_fnt/mirror/linpack/hpl-2.3/testing/
```

### 1. Configuración del archivo `HPL.dat`

Define los parámetros del sistema de ecuaciones lineales en `/opt/hpc_fnt/mirror/linpack/hpl-2.3/testing/HPL.dat` (por ejemplo, con `nano HPL.dat`). Los valores críticos son:

| Parámetro | Función | Prueba local (1 nodo) | Prueba inicial (30 nodos) |
| :--- | :--- | :--- | :--- |
| **N** | Dimensión de la matriz cuadrada | 20000 | 20000 |
| **NB** | Tamaño del bloque de distribución | 192 | 192 |
| **P** | Filas en la malla de procesos MPI | 1 | 5 |
| **Q** | Columnas en la malla de procesos MPI | 1 | 6 |
| **P × Q** | Total de procesos MPI (debe igualar a `-np`) | 1 | 30 |

> **Regla de consistencia:** El producto `P × Q` en `HPL.dat` debe coincidir exactamente con el número de procesos indicado en `-np` al ejecutar `mpirun`; de lo contrario, `xhpl` abortará inmediatamente.

### 2. Prueba local de LINPACK (línea base en 1 nodo)

Desde `/opt/hpc_fnt/mirror/linpack/hpl-2.3/testing/` y con `HPL.dat` ajustado a `P = 1, Q = 1`, mide el rendimiento individual de una iMac M4 (`R(1)`) para establecer la línea base antes de distribuir el cálculo:

```bash
mpirun -np 1 --hostfile /opt/hpc_fnt/mirror/hosts --map-by ppr:1:node --display-map -x OPENBLAS_NUM_THREADS=4 ./xhpl
```

*Criterio de éxito:* El *benchmark* finaliza con estado `PASSED`, reportando el tiempo de ejecución y el rendimiento en GFLOPS.

### 3. Ejecución distribuida de LINPACK (clúster de 30 nodos)

Desde `/opt/hpc_fnt/mirror/linpack/hpl-2.3/testing` en el Nodo Maestro y con `HPL.dat` actualizado a `P = 5, Q = 6`, lanza el *benchmark* distribuido hacia las 30 iMac para medir el rendimiento agregado (`R_max`):

```bash
mpirun -np 30 --hostfile /opt/hpc_fnt/mirror/hosts --map-by ppr:1:node --display-map -x OPENBLAS_NUM_THREADS=4 ./xhpl
```

*Criterio de éxito:* El *benchmark* finaliza con estado `PASSED`, registrando el tiempo total y el rendimiento agregado en GFLOPS (`R_max`) para calcular la eficiencia paralela frente a `R(1)`.
