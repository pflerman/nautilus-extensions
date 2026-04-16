# nautilus-extensions

Extensiones para GNOME Files (Nautilus) que uso en Fedora, parcheadas para que funcionen con Nautilus 4.x moderno.

## nautilus-copypath

Agrega "Copy Path" / "Copy Paths" al menú contextual de Nautilus para copiar la ruta absoluta de los archivos seleccionados (o del directorio actual) al portapapeles.

Basado en [ronen25/nautilus-copypath](https://git.sr.ht/~ronenk17/nautilus-copypath) por Ronen Lapushner.

### Fix para Fedora 43 / Nautilus 4.1

El upstream falla al cargar en Fedora 43 con este traceback:

```
ValueError: Namespace Nautilus is already loaded with version 4.1
```

Causas:
1. El archivo importaba `from gi.repository import Nautilus, ...` **antes** de llamar `gi.require_versions(...)`, así que el `require_versions` posterior no tenía efecto.
2. Pedía `Nautilus 4.0`, pero Fedora 43 trae Nautilus 4.1, ya cargado por el host (`libnautilus-python.so`). No se puede ni se debe re-pinear desde la extensión.

Fix:
- Mover los imports de `gi.repository` **después** de `gi.require_versions`.
- Quitar `Nautilus` de `require_versions` (el host ya lo cargó; pinear acá rompe).
- Mantener `Gdk` y `Gtk` pineados a 4.0.

### Instalación

```bash
sudo dnf install nautilus-python
mkdir -p ~/.local/share/nautilus-python/extensions
cp nautilus-copypath.py ~/.local/share/nautilus-python/extensions/
nautilus -q   # reinicia nautilus para que cargue la extensión
```

Verificar que cargó sin errores:

```bash
NAUTILUS_PYTHON_DEBUG=misc nautilus --no-default-window
```

No debería aparecer ningún `Traceback` mencionando `nautilus-copypath`.

### Uso

Click derecho sobre uno o más archivos/carpetas en Nautilus → "Copy Path" / "Copy Paths".
También funciona en el fondo de una carpeta para copiar la ruta del directorio actual.

## Licencia

`nautilus-copypath.py` está bajo GPL-v3+ (ver header del archivo). El resto de este repo es del mismo autor original más mis modificaciones bajo la misma licencia.
