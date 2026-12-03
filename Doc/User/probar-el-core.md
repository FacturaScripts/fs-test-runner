## 🧬 Probar el core de FacturaScripts

Con `--test-core` se ejecuta la suite de tests del propio core, sin plugins. En este modo `plugins.txt` se ignora.

```bash
./run-tests.sh --test-core
```

Sin más opciones se prueba el core de la rama `master` de GitHub (repositorio `NeoRazorX/facturascripts`), que se descarga a una caché compartida. El zip se identifica por su commit: si `master` no ha cambiado se reutiliza, y si hay commits nuevos se descarga el nuevo y se borran los anteriores.

## 📁 Probar tu core local

1. Indica la carpeta de tu core con `--core`. Debe contener `Core/Kernel.php`; si no, el script se detiene con un error.
2. Ejecuta:

```bash
./run-tests.sh --test-core --core /ruta/a/facturascripts
```

Del core local se copian los archivos al contenedor excepto `vendor`, `Plugins`, `MyFiles`, `Dinamic` y `config.php`. `Dinamic` se reconstruye dentro del contenedor y las dependencias de Composer se instalan allí.

## 🎯 Combinar con otras opciones

```bash
./run-tests.sh --test-core --php 8.3 --db mysql
./run-tests.sh --test-core --filter NombreDelTest
```

También puedes usar `--serial` y `--update-core` (este último fuerza a descargar de nuevo `master`).

⚠️ Con `--core` sin `--test-core`, tu core local se usa para probar plugins, no para ejecutar su propia suite.

⚠️ Los tests del core se ejecutan con el `phpunit.xml` del core; los de plugins, con `phpunit-plugins.xml`.

## 🔗 Ver también

- [que-es-y-requisitos.md](que-es-y-requisitos.md)
- [ejecutar-tests-de-plugins.md](ejecutar-tests-de-plugins.md)
- [versiones-de-php-y-bases-de-datos.md](versiones-de-php-y-bases-de-datos.md)
- [logs-y-solucion-de-problemas.md](logs-y-solucion-de-problemas.md)
