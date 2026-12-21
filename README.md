# Complementos de la comunidad para Chac Mool Messenger

Este repositorio es el catálogo de complementos **de la comunidad** de
[Chac Mool Messenger](https://github.com/rdarkstar/ChacMool). Chac Mool los
muestra en **Complementos → Actualizar → Comunidad**, desde donde se pueden
descargar y activar.

Los complementos que el equipo de Chac Mool revisó y mantiene están en
[emesene-supported-plugins](https://github.com/rdarkstar/emesene-supported-plugins).

> Los complementos de este catálogo los escriben otras personas. Se revisan
> antes de aceptarlos, pero no tienen el mismo soporte que los del catálogo
> de soportados.

## Requisitos

- **Python 3** y **GTK 3** (PyGObject). Los complementos de emesene 2
  (Python 2, PyGTK) no funcionan sin adaptarlos.
- Deben funcionar en **Linux y Windows**. Si algo solo funciona en uno de
  los dos, el complemento debe detectarlo y no fallar en el otro; indícalo en
  la descripción.
- Sin dependencias que no traiga Chac Mool. Si de verdad necesitas una,
  impórtala dentro de una función con `try/except ImportError` y explica en
  la descripción qué hay que instalar.
- Licencia compatible con la de Chac Mool: **GPL 3 o posterior**.

## Estructura

Cada complemento es una carpeta en la raíz del repositorio:

```
mi_complemento/
├── __init__.py      obligatorio (puede tener solo un comentario)
├── plugin.py        obligatorio: aquí va la clase Plugin
├── meta.json        obligatorio: datos del complemento
└── otros .py        opcionales
```

- **El nombre de la carpeta es el identificador** del complemento: en
  minúsculas, sin espacios ni acentos, con `_` para separar palabras
  (`mi_complemento`). No uses el nombre de un complemento que ya traiga Chac
  Mool o que esté en otro catálogo.
- **No subas** carpetas `__pycache__` ni archivos `.pyc`.

### plugin.py

```python
# -*- coding: utf-8 -*-
'''Qué hace el complemento, en pocas palabras.'''

from plugin_base import PluginBase


class Plugin(PluginBase):

    def __init__(self):
        PluginBase.__init__(self)

    def start(self, session):
        '''Se llama al activar el complemento (y en cada inicio de sesión).
        Aquí te suscribes a señales o registras lo que necesites.'''
        self.session = session
        return True

    def stop(self):
        '''Se llama al desactivarlo y al cerrar la sesión: deshaz TODO lo
        que hiciste en start() (señales, temporizadores, ventanas).'''
        return False

    def config(self, session):
        '''Solo si en meta.json pones "configurable": true. Abre la ventana
        de configuración.'''
        pass
```

Reglas importantes:

- **Importa tus otros archivos con importación relativa:**
  `from . import mi_modulo`. La forma de Python 2 (`import mi_modulo`)
  falla en Python 3 y el complemento no carga.
- **`stop()` debe dejar todo como estaba.** Chac Mool detiene los
  complementos al cerrar sesión y los vuelve a iniciar con la sesión nueva.
- Guarda tus opciones en `session.config` con un prefijo que indique el tipo
  y el nombre de tu complemento, por ejemplo
  `session.config.get_or_set('b_mi_complemento_activo', True)`
  (`b_` sí/no, `i_` número, `s_` texto).
- Los textos que se muestran al usuario van con `_('Texto en inglés')` para
  que se puedan traducir.
- Nada que bloquee la interfaz: lo que use la red o tarde (descargas,
  consultas a sitios) va en un hilo aparte, y los cambios a la ventana se
  hacen de vuelta en el hilo principal con `GLib.idle_add`.

### meta.json

```json
{
    "name" : "Mi complemento",
    "version" : 1,
    "required emesene version" : "3.0.4",
    "configurable" : false,
    "description" : "Qué hace, en una o dos frases. Si solo funciona en Linux o en Windows, dilo aquí.",
    "authors" : [["Tu nombre", "https://tu-sitio-o-github"]]
}
```

| Campo | Qué es |
|---|---|
| `name` | Nombre que se muestra. |
| `version` | Número entero. **Súbelo en cada cambio**: así Chac Mool avisa a quien ya lo tiene que hay una actualización. |
| `required emesene version` | Versión mínima de Chac Mool con la que funciona. |
| `configurable` | `true` si tu clase tiene `config()`. |
| `description` | Descripción que se ve en la lista de complementos. |
| `authors` | Lista de `[nombre, contacto]`. |

El archivo debe estar en **UTF-8** y ser JSON válido (sin comas al final).

## Antes de enviarlo

Revisa que:

- [ ] Se descarga y se activa desde **Complementos** sin errores en la
      ventana de depuración.
- [ ] Hace lo que dice, y al **desactivarlo** deja de hacerlo.
- [ ] Funciona después de **cerrar sesión y volver a entrar**.
- [ ] Lo probaste en Linux y en Windows (o la descripción dice en cuál
      funciona).
- [ ] No hay `__pycache__` ni archivos que no sean del complemento.

## Cómo enviarlo

1. Haz un *fork* de este repositorio.
2. Agrega la carpeta de tu complemento en la raíz.
3. Abre un *pull request* explicando qué hace y en qué sistemas lo probaste.

Si un complemento deja de funcionar con una versión nueva de Chac Mool y
nadie lo corrige, se puede retirar del catálogo.
