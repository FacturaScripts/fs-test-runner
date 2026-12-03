## 🧪 Qué es fs-test-runner

fs-test-runner es una herramienta que ejecuta los tests unitarios (PHPUnit) de tus plugins de FacturaScripts, o los del propio core, dentro de contenedores Docker. Se compone de un script (`run-tests.sh`) y de la carpeta `docker/`.

Cada ejecución prueba el código en instalaciones limpias de FacturaScripts, una por cada versión de PHP (de la 8.1 a la 8.6), contra MySQL y PostgreSQL (y, si lo pides, MariaDB). Tu instalación habitual de FacturaScripts no se toca.

## 📋 Requisitos

1. **Docker**, abierto y funcionando, con `docker compose` en su versión 2. El script comprueba las tres cosas y se detiene con un mensaje de error si falta alguna.
2. **Bash** para lanzar `run-tests.sh`. Funciona en Linux, macOS y Windows (con Git Bash o con WSL).
3. **Conexión a internet** en la primera ejecución (se construyen las imágenes y se descargan dependencias con Composer) y siempre que se use el core de la rama `master`, que se descarga de GitHub.
4. Uno o varios plugins de FacturaScripts con tests en su carpeta `Test/main`, o un core de FacturaScripts si vas a probar el core.

⚠️ La primera vez se construyen seis imágenes de PHP y se instalan las dependencias: tarda varios minutos.

⚠️ Si usas WSL, activa tu distribución en Docker Desktop (Settings → Resources → WSL integration) y pulsa Apply & restart. Si no, el script no encontrará Docker.

## 🚀 Primeros pasos

1. Descarga o clona el repositorio y abre una terminal Bash en su carpeta (en Windows, Git Bash).
2. Añade la ruta de tu plugin a `plugins.txt` (mira [ejecutar-tests-de-plugins.md](ejecutar-tests-de-plugins.md)).
3. Ejecuta:

```bash
./run-tests.sh
```

4. Al terminar verás una tabla con una fila por cada combinación de PHP y base de datos.

Para ver todas las opciones:

```bash
./run-tests.sh --ayuda
```

## 🧱 Qué crea en tu equipo

- Contenedores y volúmenes de Docker (proyecto `fs-test-runner`): una instalación por versión de PHP, las bases de datos y una caché compartida (zip del core y caché de Composer).
- La carpeta `logs/` del repositorio, con el registro de cada ejecución.
- No se publica ningún puerto de las bases de datos en tu equipo.

## 🔗 Ver también

- [ejecutar-tests-de-plugins.md](ejecutar-tests-de-plugins.md)
- [probar-el-core.md](probar-el-core.md)
- [versiones-de-php-y-bases-de-datos.md](versiones-de-php-y-bases-de-datos.md)
- [logs-y-solucion-de-problemas.md](logs-y-solucion-de-problemas.md)
