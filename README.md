# hpc_fnt

para correr el script en todos los nodos agregados:
`mpirun -np 2 --hostfile hosts --map-by ppr:1:node ./mpi_test`

para correr localmente:
`mpirun -np 1 ./mpi_test`
