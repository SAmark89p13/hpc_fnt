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
