# Pruebas LINPACK

Esta carpeta reúne las pruebas de rendimiento del proyecto HPC-FNT, un clúster de iMac con chips M4 que utiliza OpenMPI para distribuir cálculos entre los nodos. Se realizarán dos tipos de benchmark LINPACK:

| Prueba | Carpeta | Descripción |
| :--- | :--- | :--- |
| **LINPACK para CPU** | [`linpack_cpu/`](linpack_cpu/) | Mide el rendimiento de cálculo de la CPU. En los equipos M4 se consideran pruebas de precisión FP32 y FP64. |
| **LINPACK para GPU** | `linpack_gpu/` | Mide el rendimiento de la GPU mediante Metal. En esta versión se contempla FP32; FP64 no está disponible de forma nativa en MPS. |

Cada tipo de prueba tiene su propia carpeta y README con instrucciones y detalles específicos:

- Para CPU, consulta [`linpack_cpu/README.md`](linpack_cpu/README.md).
- Para GPU, consulta `linpack_gpu/README.md`.

Las pruebas pueden ejecutarse en una iMac para medir el rendimiento de un nodo o distribuirse entre los nodos del clúster. Antes de iniciar un benchmark distribuido, verifica la conectividad y la configuración de OpenMPI descritas en el README principal del repositorio.