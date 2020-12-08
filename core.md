<a id="start">
    <h1> В ядре содержатся следующие модули: </h1>
</a>

> По сути **`core`** является связующим интерфейсом между библиотекой для работы с графическими примитивами (**`graphic_lib`**) и библиотекой для работы с изображениями (**`image_lib`**)

1. [**`__init__.py`**](#init) — инициализирует ядро
1. [**`_core.py`**](#core) — ядро для работы с примитивами и с изображениями
1. [**`_defaults.py`**](#defaults) — хранит стандартные настройки объектов
1. [**`_custom_objects.py`**](#custom_objects) — содержит новые настраиваемые объекты

***

<a name="init">
    <h2>  __init__.py </h2>
</a>

Инициализирует ядро:

```diff
from . import core

!~ __version__ = "in developing ..." ~!

__all__ = ["core"]
```

***

<a name="core">
    <h2>  _core.py </h2>
</a>

Ядро для работы с примитивами и изображениями:

```
from .image_lib._image_core import *
from .graphic_lib._graphic_core import *
from ._custom_objects import *
from ._defaults import *
```

***

<a name="defaults">
    <h2>  _defaults.py </h2>
</a>

Стандартные настройки графических примитивов и изображений, которые создаёт пользователь:

*Часть настроек* **`graphic_lib`**:
```
DEFAULT_USED_EVENTS: Tuple[str] - события, которые используются в редакторе

DEFAULT_FIRST_COLOR: str - основной цвет или цвет обводки для графического примитива
DEFAULT_SECOND_COLOR: str - дополнительный цвет (цвет заливки) для графического примитива
DEFAULT_CHANGE_COLOR = 'green' - цвет графического примитива при его смене
DEFAULT_BRUSH_SIZE: int - размер кисти
DEFAULT_CHANGE_COLOR - цвет графического примитива при его смене на прошлый
DEFAULT_THICKNESS: int - ширина обводки графического примитива

DEFAULT_CANVAS_W: int - ширина слоя (canvas'a)
DEFAULT_CANVAS_H: int - высота слоя (canvas'a)
DEFAULT_CANVAS_BG: str - заливка слоя (canvas'a)
```

*Часть настроек* **`image_lib`**:
```
DEFAULT_FILTERS_1 = [
                    "blur",
                    "contour",
                    "edge enhance",
                    "emboss",
                    "find edges",
                    "smooth"
                    ] - список фильтров первой группы

DEFAULT_FILTERS_2 = [
                    "color",
                    "contrast",
                    "brightness",
                    "sharpness"
                    ] - список фильтров второй группы

DEFAULT_FILTERS_3 = [
                    "negative",
                    "gray scale",
                    "solarize"
                    ] - список фильтров третьей группы

```

***

<a name="custom_objects">
    <h2> _custom_objects.py </h2>
</a>

``` 
CustomCanvas(tkinter.Canvas) - для того, чтобы не портить canvas из моудля tkinter создадим класс с расширенными полями и методами
        
      Атрибуты класса при инициализации:
            * old_point: None or Tuple[int] - временное хранилище прошлых координат точки
            * obj_oval: None or Oval - временное хранилище эллипса
            * obj_line: None or Line - временное хранилище прямой (отрезка)
            * obj_rectangle: None or Rectangle - временное хранилище прямоугольника
            * obj_horizontal_axis: None or Line - временное хранилище для горизонтальной оси
            * obj_vertical_axis: None or Line - временное хранилище для вертиальной оси
            * line_sequences: list - хранение последовательности линий
            * obj_storage: dict - хранилище графических примитивов на слое (canvas'e)
            * start_point: None or Tuple[int, int] - хранит начальную точку для многоугольников
            * modified_objs = [] - хранит список тэгов изменённых объектов
            * obj_tag: None or str - временное хранилище tag'ов объектов, на которые нажимает пользователь
            * hover: bool - хранит логическое значение, находится ли курсор над canvas'ом или нет
            * img: dict - словарь для хранения информации о холстах
            * undo: dict - список для хранения метод с каким из двух типов объектов мы работали (с графическими примитивами или с фото)
```

***