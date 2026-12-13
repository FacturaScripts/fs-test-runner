## 🔌 Qué se ejecuta

Por defecto, `run-tests.sh` prueba los plugins que indiques en `plugins.txt`. Se ejecutan los tests de la carpeta `Test/main` de cada plugin que la tenga, con todos los plugins de `plugins.txt` instalados y activados.

Puedes usar otro archivo de plugins (dentro o fuera de la carpeta del proyecto) con `--plugins-file RUTA`; más abajo, en *Formato de plugins.txt*.

## 📝 Formato de plugins.txt

1. Escribe una ruta por línea: la carpeta del plugin, la que contiene su `facturascripts.ini`.
2. Las líneas vacías y las que empiezan por `#` se ignoran.
3. Puedes usar rutas de Linux, macOS o Windows (`C:/Users/...` o con barras invertidas). Se admite `~`. En WSL, las rutas `C:/...` se convierten a `/mnt/c/...`.

```text
# Mis plugins
/home/usuario/plugins/MiPlugin
C:/Users/usuario/plugins/OtroPlugin
```

Si un plugin necesita otros (clave `require` de su `facturascripts.ini`), añade también la ruta de esos plugins: se instalan y activan antes, ordenados según sus dependencias.

El archivo no tiene por qué ser el `plugins.txt` del proyecto: con `--plugins-file RUTA` puedes usar
cualquiera, dentro o fuera de la carpeta del script. Las rutas relativas de `--plugins-file` (y de
`--core`) se resuelven contra la carpeta donde ejecutas el script; las rutas relativas de dentro del
archivo se resuelven contra la carpeta donde está el archivo. El script puede lanzarse desde
cualquier carpeta (ruta absoluta, symlink o `$PATH`).

⚠️ El script se detiene con un error si el archivo de plugins no existe, si una carpeta no existe, si no tiene `facturascripts.ini`, si el archivo no tiene ninguna ruta o si ningún plugin tiene `Test/main` (ni carpetas extra, ver más abajo).

## ▶️ Ejecutar

```bash
./run-tests.sh
```

## 🎛️ Opciones

| Opción | Qué hace |
|---|---|
| `--php 8.3,8.4` | Versiones de PHP a usar (8.1 a 8.6). Por defecto, las seis. |
| `--db mysql,postgres` | Bases de datos: `mysql`, `postgres` y/o `mariadb`. Por defecto, mysql y postgres. |
| `--core RUTA` | Usa tu propio core en vez de descargar el de la rama `master`. |
| `--filter Nombre` | Ejecuta solo una clase o método de test (el `--filter` de PHPUnit). |
| `--plugins-file RUTA` | Usa otro archivo de plugins en vez del `plugins.txt` del proyecto. |
| `--serial` | Ejecuta versiones y bases de datos una detrás de otra, en vez de a la vez. |
| `--update-core` | Fuerza a descargar de nuevo el core de `master`. |
| `--stop` | Detiene los contenedores (se conservan los datos). |
| `--reset` | Borra contenedores, volúmenes y caché; pide confirmación. |
| `--test-core` | Prueba el core, no los plugins (ver [probar-el-core.md](probar-el-core.md)). |
| `--ayuda` | Muestra la ayuda. |

Ejemplos:

```bash
./run-tests.sh --php 8.3 --db mysql
./run-tests.sh --php 8.4 --filter MiTest
./run-tests.sh --core /ruta/a/facturascripts
./run-tests.sh --plugins-file /ruta/a/mis-plugins.txt
./run-tests.sh --serial
```

⚠️ Una opción desconocida detiene el script y muestra la ayuda.

## 🗂️ Carpetas de tests adicionales

Además de `Test/main`, el script detecta carpetas `Test/<Otra>` que contengan un archivo `install-plugins.txt`: una lista de plugins separados por comas, en orden de activación. Cada una se prueba en una pasada aparte, solo con los plugins de su lista.

1. Si un plugin de la lista no está en `plugins.txt`, se busca en la misma carpeta que el plugin que tiene la carpeta de tests.
2. Si tampoco está ahí, el script se detiene y te dice qué plugin falta.
3. Esos plugins solo se usan en esa pasada.

## 🧹 Qué ocurre en cada pasada

1. Se parte de una carpeta `Dinamic` limpia y se copian los plugins (con `composer install --no-dev` si tienen `composer.json` y no tienen `vendor`).
2. Se recrea una base de datos vacía y se vacía `MyFiles`.
3. Se activan los plugins en orden de dependencias y se lanza PHPUnit.
4. Al terminar se quitan los plugins, los datos de `MyFiles` y `Test/Plugins`, y se restaura `Dinamic`.

Los plugins se copian al contenedor sin `.git`, `.github`, `.idea` ni `node_modules`; tu carpeta original no se modifica.

## 📊 Leer el resultado

Al final se muestra una tabla con PHP, base de datos, estado, segundos y resumen:

| Estado | Significado |
|---|---|
| `OK` | Todos los tests pasan. |
| `FALLO` | Algún test falla. Mira el log. |
| `ERROR` | No se pudieron ejecutar (no se activa el plugin, falla Composer, no se prepara el core...). |
| `SIN-TEST` | PHPUnit no ejecutó ningún test (por ejemplo, un `--filter` que no coincide). |

El script termina con código 0 solo si todas las combinaciones están en `OK`.

## 🔗 Ver también

- [que-es-y-requisitos.md](que-es-y-requisitos.md)
- [probar-el-core.md](probar-el-core.md)
- [versiones-de-php-y-bases-de-datos.md](versiones-de-php-y-bases-de-datos.md)
- [logs-y-solucion-de-problemas.md](logs-y-solucion-de-problemas.md)
