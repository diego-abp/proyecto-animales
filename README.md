# Simulador de ecosistema virtual

Proyecto educativo de simulación de un ecosistema desarrollado en Python, con programación orientada a objetos (POO). Incluye animales carnívoros, herbívoros y omnívoros, plantas, ciclos de simulación y un sistema para guardar y recuperar partidas.

## Características

- Entidades con comportamientos diferenciados: carnívoros, herbívoros, omnívoros y plantas.
- Simulación por ciclos y resumen del estado del ecosistema.
- Interfaz de línea de comandos y visualización gráfica mediante Pygame.
- Una interfaz adicional con Tkinter, implementada en `vista/gui.py`.
- Guardado de partidas en JSON, copias de seguridad y autoguardado configurable.

## Requisitos

- Python 3.
- [Pygame](https://www.pygame.org/) para la visualización gráfica.

Desde la raíz del repositorio, crea un entorno virtual e instala la dependencia:

```bash
python -m venv .venv
```

Activa el entorno con `source .venv/bin/activate` en Linux o macOS, o con `.venv\Scripts\Activate.ps1` en PowerShell. Luego ejecuta:

```bash
python -m pip install -r requirements.txt
```

En Linux, Tkinter puede requerir un paquete adicional si se usa la interfaz alternativa.

## Ejecución

Desde la raíz del repositorio:

```bash
python "proyecto especies.py"
```

El menú principal permite iniciar la simulación, guardar o cargar partidas, configurar el autoguardado y consultar los archivos guardados. La opción **1** abre la vista Pygame cuando está disponible; si no lo está, el programa intenta continuar con una visualización en consola. La opción **7** inicia una vista independiente de Pygame.

> La ejecución gráfica necesita un entorno con pantalla. El proyecto no se ha verificado en todas las distribuciones o versiones de Python.

## Organización del proyecto

| Ruta | Función |
| --- | --- |
| `proyecto especies.py` | Punto de entrada y controlador |
| `logica/` | Animales, plantas y gestión del ecosistema |
| `vista/cli.py` | Menús e interfaz de consola |
| `vista/pygame_view.py` | Visualización interactiva con Pygame |
| `vista/gui.py` | Interfaz alternativa con Tkinter |
| `persistencia/` | Gestión de guardados y copias de seguridad |
| `assets/` | Recursos gráficos |
| `guardados/` | Archivos JSON de partidas |

## Desarrollo y contribuciones

El proyecto está organizado para poder ampliar las reglas de comportamiento y las interfaces sin concentrar toda la lógica en el archivo principal. Si deseas colaborar, consulta [CONTRIBUTING.md](CONTRIBUTING.md).

## Estado del proyecto

Proyecto educativo en desarrollo. Algunas funciones están sujetas a cambios. Antes de publicar una versión, conviene verificar manualmente el inicio de la interfaz, las partidas guardadas y los controles.

## Licencia

La licencia del código está pendiente de confirmación. También falta verificar la procedencia de las imágenes en `assets/fondos/` y `assets/sprites/`. La licencia del código y los permisos de esos recursos se documentarán aquí cuando se confirmen.
