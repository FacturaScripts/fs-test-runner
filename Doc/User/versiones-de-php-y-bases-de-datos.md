## 🐘 Versiones de PHP

Se admiten PHP 8.1, 8.2, 8.3, 8.4, 8.5 y 8.6. Cualquier otra versión detiene el script con un error. Por defecto se usan las seis.

```bash
./run-tests.sh --php 8.3,8.4
```

Cada versión tiene su propio contenedor (imagen `php:<versión>-cli` con las extensiones que necesita el core y Composer) y su propia instalación de FacturaScripts. PHP se configura con `memory_limit = 1024M`, `max_execution_time = 300` y zona horaria `Europe/Madrid`.

## 🗄️ Bases de datos

| Opción | Motor |
|---|---|
| `mysql` | MySQL 8.0 |
| `postgres` | PostgreSQL 16 |
| `mariadb` | MariaDB 11 |

Por defecto se usan `mysql` y `postgres`. MariaDB es opcional: su contenedor solo arranca si lo pides.

```bash
./run-tests.sh --db mariadb
./run-tests.sh --db mysql,postgres,mariadb
```

## 🔀 Combinaciones

Se prueba cada versión de PHP con cada base de datos elegida. Con los valores por defecto son 6 × 2 = 12 combinaciones; con `--php 8.3 --db mysql`, una sola.

La base de datos de cada pasada se llama `test` seguida de la versión (por ejemplo `test83` para PHP 8.3). Se borra y se recrea vacía al empezar cada pasada.

## ⏱️ En paralelo o en serie

Por defecto las versiones de PHP y, dentro de cada una, las bases de datos se ejecutan a la vez (cada base de datos usa su propia copia de trabajo). Con `--serial` se ejecutan una detrás de otra, útil si tu equipo va justo de recursos.

```bash
./run-tests.sh --serial
```

## 🧹 Parar y empezar de cero

```bash
./run-tests.sh --stop     # detiene los contenedores, conserva los datos
./run-tests.sh --reset    # borra contenedores, volúmenes y caché
```

⚠️ `--reset` pide confirmación (responde `s` o `S`) y elimina las bases de datos de pruebas y la caché; la próxima ejecución volverá a descargar y construir.

## 🔗 Ver también

- [que-es-y-requisitos.md](que-es-y-requisitos.md)
- [ejecutar-tests-de-plugins.md](ejecutar-tests-de-plugins.md)
- [probar-el-core.md](probar-el-core.md)
- [logs-y-solucion-de-problemas.md](logs-y-solucion-de-problemas.md)
