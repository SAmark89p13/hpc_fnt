### para correr el script en todos los nodos agregados:
`mpirun -np 2 --hostfile hosts --map-by ppr:1:node ./mpi_test`

### para correr localmente:
`mpirun -np 1 ./mpi_test`

### para correr limpack en las 30 maquinas, estando en el directorio del ejecutable:
`mpirun -np 30 --hostfile /opt/hpc_fnt/mirror/hosts --map-by ppr:1:node --display-map -x OPENBLAS_NUM_THREADS=4 ./xhpl`

### para apagar todos los nodos en la red usando ssh:
```
printf "Contraseña sudo de los nodos: " && IFS= read -rs PASS && echo
for i in {2..30}; do
  user=$(printf "fnt_orid%02d" "$i")
  ip="148.226.145.$((190 + i))"
  echo "=== Apagando $user ($ip) ==="
  printf '%s\n' "$PASS" | ssh -i "$HOME/.ssh/id_ed25519" \
    -o BatchMode=yes -o ConnectTimeout=5 -o StrictHostKeyChecking=accept-new "$user@$ip" \
    "sudo -S -p '' shutdown -h now" \
    2>/dev/null && echo "APAGADO ENVIADO: $user ($ip)" || echo "SIN RESPUESTA / ERROR: $user ($ip)"
done
unset PASS
```

### para verificar que todas estén apagadas:
```
for i in {2..30}; do
  user=$(printf "fnt_orid%02d" "$i")
  ip="148.226.145.$((190 + i))"
  nc -z -G 2 "$ip" 22 2>/dev/null && echo "SIGUE ENCENDIDO: $user ($ip)" || echo "APAGADO / SIN PUERTO 22: $user ($ip)"
done
```

### para clonar el repo en todas las maquinas conectadas por ssh:
```
printf "Contraseña sudo de los nodos: " && IFS= read -rs PASS && echo
for i in {2..30}; do
  user=$(printf "fnt_orid%02d" "$i")
  ip="148.226.145.$((190 + i))"
  echo "=== Clonando en $user ($ip) ==="
  printf '%s\n' "$PASS" | ssh -i "$HOME/.ssh/id_ed25519" \
    -o BatchMode=yes -o ConnectTimeout=5 -o StrictHostKeyChecking=accept-new "$user@$ip" \
    "sudo -S -p '' sh -c 'mkdir -p /opt && cd /opt && if [ -d hpc_fnt/.git ]; then echo YA_EXISTE; else GIT_TERMINAL_PROMPT=0 git clone https://github.com/SAmark89p13/hpc_fnt.git && chown -R $user /opt/hpc_fnt && echo CLONADO_OK; fi'" \
    || echo "ERROR o SIN CONEXIÓN en $user ($ip)"
done
unset PASS
```

### para actualizar el repo en todas las maquinas por ssh (git pull)
```
printf "Contraseña sudo de los nodos: " && IFS= read -rs PASS && echo
for i in {2..30}; do
  user=$(printf "fnt_orid%02d" "$i")
  ip="148.226.145.$((190 + i))"
  echo "=== Actualizando $user ($ip) ==="
  printf '%s\n' "$PASS" | ssh -i "$HOME/.ssh/id_ed25519" \
    -o BatchMode=yes -o ConnectTimeout=5 -o StrictHostKeyChecking=accept-new "$user@$ip" \
    "sudo -S -p '' env GIT_TERMINAL_PROMPT=0 git -C /opt/hpc_fnt -c safe.directory=/opt/hpc_fnt pull origin main" \
    || echo "ERROR o SIN CONEXIÓN en $user ($ip)"
done
unset PASS
```

### para verificar que todos los nodos estan en el mismo commit:
```
for i in {2..30}; do
  user=$(printf "fnt_orid%02d" "$i")
  ip="148.226.145.$((190 + i))"
  ssh -i "$HOME/.ssh/id_ed25519" -o BatchMode=yes -o ConnectTimeout=3 "$user@$ip" \
    "echo -n '$user ($ip): '; git -C /opt/hpc_fnt -c safe.directory=/opt/hpc_fnt rev-parse --short HEAD" \
    2>/dev/null || echo "$user ($ip): SIN CONEXIÓN"
done
```
