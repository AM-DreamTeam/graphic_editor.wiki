<a id="start">
    <h1> В библиотеке содержатся следующие модули: </h1>
</a>

1. [**`__init__.py`**](#init) — инициализирует ядро для работы с изображениями
2. [**`_image_core.py`**](#_image_core) — ядро для работы с изображениями
3. [**`_image_processing.py`**](#_image_processing) — содержит все методы для работы с изображениями
***

<a name="init">
    <h2>  __init__.py </h2>
</a>

Инициализирует графическое ядро:

```diff
from . import _graphic_core

!~ __version__ = "in developing ..." ~!

__all__ = ["_graphic_core"]
```

***
