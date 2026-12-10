# HIGH PERFOMANCE COMPUTER FACULTAD NEGOCIOS Y TECNOLOGÍAS

## Propósito de este Proyecto
El objetivo de este experimento es realizar un Clúster heterogéneo de supercomputación con 30 iMac M4 con las herramientas Objective-C++, Metal y OpenMPI. Este Clúster tendrá como nombre HPC-FNT.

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
En el laboratorio de iMacs de la Facultad de Negocios y Tecnologías hay treinta equipos Mac con chip M4. Para realizar el experimento, el primer paso es definir la arquitecuta de red que tendrá el clúster, definiendo las IP para cada uno de los nodos del clúster y definiendo el rol de cada computadora. Se debe establecer un equipo de cómputo como el Nodo Maestro y al resto como Nodos de Cómputo.

Asimismo, con el propósito de realizar conexión por medio de SSH, es estrictamente obligatorio activar la conexión remota para cada uno de los equipos de cómputo a tráves de la siguiente ruta:
System Settings ->  General -> Sharing -> Marcar la opción "Remote Login"

Para poder realizar PING entre los equipos de cómputo, se les ha asignado una dirección IP fija a cada uno de ellos a partir de su etiqueta. A continuación, se presenta la tabla general de las direcciones IP de las computadoras y el rol de cada una dentro del Clúster.

| MAC | NOMBRE | IP (RESERVADA/ESTATICA) | ROL DENTRO DEL CLÚSTER|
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

Dónde: Las pruebas FP32 y FP64 son benchmarks que miden la capacidad de cálculo de punto flotante (operaciones con decimales) de un CPU o GPU utilizando distintos niveles de precisión numérica.

Dada la compatibilidad actual con los chips Apple Silicon M4, no se podrá ejectuar la prueba de GPU con Metal ni combinando CPU + GPU en FP64, sin embargo, en este experimento se llevarán a cabo las demás pruebas.

## 3. Instalación de las Dependencias en las iMac
Para que el clúster funcione correctamente, se deben instalar los programas y dependencias necesarias. Para ello, en este experimento se utilizarán las siguientes herramientas:

HERRAMIENTA | FUNCIÓN DENTRO DEL CLÚSTER | COMANDO DE INSTALACIÓN |
| :--- | :--- | :--- |
| XCODE | Provee los compiladores, encabezados del sistema y herramientas necesarias para transformar el código fuente de LINPACK y de las librerías en ejecutables nativos para el chip M4.  | xcode-select --install |
| OPEN-MPI | Permite que las treinta Mac trabajen como una sola máquina. Divide la tarea, envía bloques de datos por la red entre las IPs y sincroniza los resultados.| brew install open-mpi | 
| OPEN-BLAS | Ejecuta las operaciones pesadas de multiplicación de matrices y resolución de ecuaciones lineales que mide LINPACK en cada nodo. | brew install openblas |

## 4. Configurar los Nodos del Clúster
Para configurar correctamente la arquitectura de la red, se debe de crear un archivo llamado *hosts* en la carpeta /opt/ donde el contenido sea exclusivamente una lista sin numerar de los nodos del Clúster. La lista deberá de ser algo parecido a lo siguiente:
FNT_ORID01@192.168.1.191 slots=1
FNT_ORID02@192.168.1.192 slots=1
FNT_ORID03@192.168.1.193 slots=1
FNT_ORID04@192.168.1.194 slots=1
FNT_ORID05@192.168.1.195 slots=1
FNT_ORID06@192.168.1.196 slots=1
...
FNT_ORID30@192.168.1.220 slots=1

Justificación de por qué se necesita crear en /opt/:

### 