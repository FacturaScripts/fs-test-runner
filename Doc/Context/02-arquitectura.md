# Arquitectura

## Piezas
- `run-tests.sh` (en el equipo): opciones (`--php`, `--db`, `--core`, `--filter`, `--plugins-file`, `--test-core`, `--serial`, `--update-core`, `--stop`, `--reset`, `--ayuda`), validación, lectura del archivo de plugins, arranque de Docker, copia del código a los contenedores y tabla final. Sale con 0 solo si todas las combinaciones son OK. Siguiendo enlaces simbólicos encuentra su carpeta real (puede estar en el `$PATH`); `DIRECTORIO_INICIAL` guarda la carpeta de origen.
- `plugins.txt`: una ruta de plugin por línea (debe contener `facturascripts.ini`); `#` comenta. Deben incluirse también las dependencias (`require`). Con `--plugins-file RUTA` se usa otro archivo (dentro o fuera del proyecto). Las rutas relativas de `--plugins-file` y `--core` se resuelven contra la carpeta de origen; las relativas de dentro del archivo, contra la carpeta del archivo.
- `docker/Dockerfile`: `php:<versión>-cli` + extensiones (bcmath, gd, gmp, intl, mysqli, pdo_mysql, pgsql, pdo_pgsql, soap, zip, mbstring), Composer, `custom.ini` (memory 1024M, zona Europe/Madrid).
- `docker/docker-compose.yml`: servicios `test81`..`test86` (un volumen `fsNN` por versión), `mysql:8.0`, `postgres:16` y `mariadb:11` (solo con perfil `mariadb`). Sin puertos publicados. Credenciales root/root. Volumen compartido `fs_cache` (zip del core y caché de Composer).
- `docker/scripts/ejecutar.sh` (dentro del contenedor): subcomandos `descargar-core`, `preparar-core <local|descarga>`, `probar`.
- `preparar-bd.php`: recrea la BD (`test<PHP>`, p. ej. `test83`) y escribe `config.php`. `ordenar-plugins.php`: orden por dependencias. `habilitar-plugins.php`: activa plugins con `Plugins::enable`.

## Flujo
1. Lee el archivo de plugins (`plugins.txt` o el de `--plugins-file`); detecta `Test/main` y carpetas `Test/<X>/install-plugins.txt`.
2. `docker compose up -d --build --wait` de motores y servicios pedidos.
3. Descarga el core de `master` (zip identificado por SHA del commit, vía API de GitHub) salvo con `--core`.
4. Por cada PHP (en paralelo): copia plugins por `tar`, prepara el core (rsync o zip) e instala Composer.
5. Por cada motor (en paralelo): copia de trabajo propia, y `pasada`: limpia `Dinamic`, copia solo los plugins de la pasada, recrea BD, activa plugins, copia los tests a `Test/Plugins` y ejecuta `phpunit-plugins.xml` (o `phpunit.xml` para el core).
6. Resumen por línea `RESUMEN[...]` del log; estados OK, FALLO, ERROR, SIN-TEST. Logs en `logs/php<v>_<bd>.log` y `php<v>_preparacion.log`.
