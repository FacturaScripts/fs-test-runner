## 📜 Dónde están los logs

Los logs completos se guardan en la carpeta `logs/` del repositorio, un archivo por combinación:

| Archivo | Contenido |
|---|---|
| `logs/php<versión>_<bd>.log` | Salida completa de la ejecución (por ejemplo `php8.3_mysql.log`). |
| `logs/php<versión>_preparacion.log` | Preparación de esa versión: copia de plugins y core, instalación de dependencias. |

Al final de cada ejecución se indica la ruta de los logs.

## 🔎 Interpretar un fallo

1. Mira la tabla final y localiza la fila con estado `FALLO` o `ERROR`.
2. Abre el log de esa combinación.
3. En `FALLO`, busca los tests que fallan en la salida de PHPUnit. Cada carpeta de tests aparece bajo `=== Tests de ... ===` y termina con una línea `RESUMEN[...]`.
4. En `ERROR`, la causa suele estar antes de los tests: activación del plugin, Composer o preparación. Si falla la preparación, mira `php<versión>_preparacion.log`.

Para repetir un caso concreto, limita la ejecución:

```bash
./run-tests.sh --php 8.3 --db mysql --filter NombreDelTest
```

## 🛠️ Problemas frecuentes

1. **«no encuentro Docker» o «Docker no responde»**: instala y abre Docker. En WSL, activa tu distribución en Docker Desktop (Settings → Resources → WSL integration) y pulsa Apply & restart.
2. **«Falta docker compose»**: actualiza Docker; se necesita `docker compose` v2.
3. **«no existe el archivo de plugins»**: la ruta de `--plugins-file` es relativa a la carpeta donde ejecutas el script; en caso de duda, usa la ruta absoluta.
4. **«la carpeta del plugin no existe» o «falta facturascripts.ini»**: revisa las rutas del archivo de plugins (`plugins.txt` o el de `--plugins-file`).
5. **«necesita el plugin X»**: un plugin tiene una carpeta de tests extra cuyo `install-plugins.txt` lista un plugin que no está en el archivo de plugins ni junto al plugin. Añade su ruta.
6. **«ningún plugin ... tiene la carpeta Test/main»**: el plugin no tiene tests donde el script los busca.
7. **No se puede descargar el core**: la descarga consulta la API de GitHub; sin conexión o con el límite de peticiones agotado falla. Reintenta más tarde.
8. **Estado `SIN-TEST`**: PHPUnit no encontró tests; revisa el valor de `--filter`.
9. **Algo quedó en mal estado**: usa `./run-tests.sh --reset` para empezar de cero.

⚠️ Si cortas una ejecución a medias pueden quedar restos en las instalaciones de pruebas; no es un problema, porque cada pasada empieza limpiando `Dinamic`, los plugins, `MyFiles` y la base de datos.

## 🧹 Qué se limpia al terminar

Al acabar cada base de datos se quitan de la copia de trabajo los plugins, los datos de `MyFiles` y `Test/Plugins`, y se restaura `Dinamic`. Los logs, los contenedores, los volúmenes y la caché se conservan hasta que uses `--reset`.

## 🔗 Ver también

- [que-es-y-requisitos.md](que-es-y-requisitos.md)
- [ejecutar-tests-de-plugins.md](ejecutar-tests-de-plugins.md)
- [probar-el-core.md](probar-el-core.md)
- [versiones-de-php-y-bases-de-datos.md](versiones-de-php-y-bases-de-datos.md)
