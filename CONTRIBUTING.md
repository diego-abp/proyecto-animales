# Cómo contribuir

Gracias por tu interés en mejorar el simulador de ecosistema.

## Antes de proponer un cambio

1. Revisa las funcionalidades y la estructura del proyecto en el [README](README.md).
2. Describe el error o la mejora de manera concreta en un issue.
3. Crea una rama específica para la modificación.
4. Mantén los cambios enfocados y evita agregar datos personales o partidas guardadas.
5. Si introduces una función nueva, explica cómo comprobarla y, cuando sea posible, añade pruebas.

## Preparación local

```bash
python -m pip install -r requirements.txt
python "proyecto especies.py"
```

Para modificaciones de lógica que no necesiten gráficos, puedes inspeccionar los módulos en `logica/` de forma independiente.

## Propuesta de cambios

En un pull request, indica:

- Qué problema resuelve.
- Qué archivos cambiaste.
- Cómo probaste el cambio.
- Si afecta a los guardados existentes.

Las contribuciones de código y documentación se publican bajo la [licencia MIT](LICENSE). Si propones una imagen, indica su origen y los permisos de uso.
