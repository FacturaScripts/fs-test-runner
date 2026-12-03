# Historia

Historial completo leído (11 commits, sin merges).

| Fecha | Commit | Qué cambió |
|---|---|---|
| 2026-10-30 | fd98aff | Primera versión: `run-tests.sh`, `docker/` (Dockerfile, compose, `ejecutar.sh`, scripts PHP), `plugins.txt`, README. |
| 2026-10-30 | 79ca58a | `@author` en cabeceras. |
| 2026-10-30 | f6fd516 | Restaurar `Dinamic` desde el zip del core antes de cada ejecución: los archivos que dejaba un plugin anterior hacían fallar la activación del siguiente (clase no encontrada). |
| 2026-11-05 | 20e8bc2 | README: la carpeta del zip se llama `fs-test-runner-main`. |
| 2026-11-13 | 59a85bf | El core se descarga de la rama `master`, no de la última release (como el CI de los plugins). |
| 2026-11-24 | cddc768 | Carpetas `Test/<X>` con `install-plugins.txt`: pasada aparte con solo los plugins de su lista (los que falten se buscan en la carpeta hermana del plugin). |
| 2026-11-26 | 4f4671f | `--test-core`; las bases de datos de una misma versión de PHP van a la vez, cada una en su copia de trabajo (`/opt/fs-run/<motor>`); opción `--serial`. |
| 2026-11-26 | 8619aa4 | Con `--core` no se copia `Dinamic` y se limpia al terminar cada ejecución. |
| 2026-11-26 | 73ccf90 | README: apartado para probar el core. |
| 2026-12-03 | 1f23519 | PHP 8.6: seis instalaciones, doce combinaciones. `mbstring` se instala solo si falta (no viene en la imagen 8.6). |
| 2026-12-03 | 79e6468 | Cada carpeta de tests se copia a `Test/Plugins` antes de ejecutarla (como la GitHub Action de los plugins), para que el autoload encuentre clases base compartidas (p. ej. `Modelo303TestCase`). |

Motivo recurrente: `Dinamic` con restos de plugins anteriores (f6fd516, 8619aa4 y `limpiar_dinamic`).
