# Puntos delicados

- **Dinamic**: los archivos que genera un plugin activado rompen la activación del siguiente. Se guarda una copia limpia (`/opt/fs-dinamic-limpio`) y se restaura al empezar cada pasada y al terminar. Con `--core` no se copia el `Dinamic` del equipo.
- **Test/Plugins**: se borra y recrea en cada carpeta de tests; en la copia de trabajo, no en el equipo.
- **Concurrencia**: PHP y motores van en paralelo; cada motor trabaja en `/opt/fs-run/<motor>`. Dos ejecuciones de `run-tests.sh` a la vez comparten contenedores y BD: no lanzarlas simultáneamente.
- **Dependencias**: las que no estén en el archivo de plugins se buscan solo como carpeta hermana para las pasadas extra; en la principal hay que listarlas.
- **Core de master**: depende de la API de GitHub (límite de peticiones, red). `--update-core` fuerza la descarga.
- **PHPUnit sale con 0 sin tests**: se detecta como SIN-TEST.
- **`--reset`** borra contenedores y volúmenes (BD y caché), con confirmación.
- **Credenciales root/root** en compose y `preparar-bd.php`: solo entorno local sin puertos expuestos.
- `plugins.txt` del repositorio es una plantilla; el usuario lo edita (en esta copia tiene cambios sin commit). Con `--plugins-file` se puede usar otro archivo (dentro o fuera del proyecto); las rutas relativas de las opciones se resuelven contra la carpeta de origen y las del archivo contra la carpeta del archivo.

## Hallazgos (sin corregir)
- `ejecutar.sh`, `probar`: tras `pasada` principal con código 2 se retorna 1, pero en las extra un 2 solo imprime un RESUMEN de error; coherente, pero el mensaje depende de que `run-tests.sh` lo lea del log.
- `run-tests.sh` línea ~337: SIN-TEST se evalúa solo si todos los RESUMEN son "No tests executed"; con varias carpetas y una vacía se muestra OK.
- `restart: unless-stopped` en los contenedores: quedan arrancados tras reiniciar Docker hasta `--stop`.
- `run-tests.sh` descarga el core con el primer servicio; si `--php` cambia, la caché `fs_cache` se comparte igualmente (correcto).
- El Dockerfile mezcla indentación con tabuladores; solo estilo.
