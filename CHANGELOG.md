# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **variantes**: descartar las que tienen comportamiento indefinido y distractores por confusiones frecuentes (QoL #546, #512) (`4641055`)

### Cambiado

- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`9dd31fa`)

### Corregido

- **cli**: salir con el código que fija cada comando (N-IDKFA-03) (`1feca37`)

### Documentación

- **readme**: actualizar información de contacto (`77a331f`)
- **manual**: validar el banco con voight health validate (`2abbc72`)
- moodle-toolbox ahora se llama voight (`d808154`)
- **manual**: validar el banco con voight validate (antes questions) (`5534bfc`)
- **readme**: códigos de salida y salida JSON en la referencia generada (N-ECO-09) (`4237443`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`f75723a`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`dbaac6e`)

### Mantenimiento

- **deps**: actualizar pines de dependencias con yutani en INGCOM-UNRN (`cb8cfc6`)
- **workflows**: actualizar actions a versiones con Node.js 24 (`c6f00b9`)
- **deps**: actualizar pin de yutani a 6e42d7ab (`bfded58`)
- **pyproject**: actualizar URLs de organización a INGCOM-UNRN (`24bfb2e`)
- **generador**: lanzar el generador con el intérprete del venv (N-IDKFA-04) (`994bc5d`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`a32733f`)
- **ruff**: reglas B (bugbear, sin B008) corregidas y exigidas en el CI (`d5c160c`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`09d2b27`)
- **deps**: subir yutani a 31f79c9 (taxonomía común de hallazgos) (`e3335af`)
- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`0a1ac8c`)
- **deps**: declarar daedalus (extra ecosistema) y myst-tools (extra languagetool) en lugar de importarlos de carpetas hermanas (N-ECO-01) (`761aee9`)

## [0.3.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`b6ed9ac`)

### Corregido

- **seguridad**: evaluar las expresiones de plantilla con una lista blanca en lugar de eval (N-IDKFA-02) (`b3ca5ae`)
- **cli**: mostrar los errores de uso como mensajes y agregar --version (N-IDKFA-01) (`427d13a`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`c2d86e4`)
- incorporar manual de uso integral y referencia tecnica (idkfa) (`46a89c0`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`06d1c80`)
- **deps**: mover las dependencias de desarrollo a dependency-groups (N-ECO-07) (`a802421`)
