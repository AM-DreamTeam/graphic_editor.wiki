## В библиотеке содержатся следующие модули:
1. [**`__init__.py`**](#init) — инициализирует графическое ядро
1. [**`_graphic_core.py`**](#graphic_core) — графическое ядро для работы с примитивами
1. [**`_defaults.py`**](#defaults) — хранит стандартные настройки графических примитивов
1. [**`_custom_objects.py`**](#custom_objects) — содержит новые настраиваемые объекты
1. **`_basic.py`** — описаны базовые функции для реализации графических примитивов
1. **`_draw.py`** — содержит все методы с логикой работы графических объектов
1. **`_events.py`** — содержит все события для работы с окном

<p align="center">
  <img src='https://www.linkpicture.com/q/Структура-graphic_lib.png' type='image'>
</p>

***

<a name="init">
    <h2>  __init__.py </h2>
</a>

```diff
from . import _graphic_core

!~ __version__ = "in developing ..." ~!

__all__ = ["_graphic_core"]
```

***

<a name="graphic_core">
    <h2>  _graphic_core.py </h2>
</a>

```
from ._custom_objects import *
from ._events import *
```

***

<a name="defaults">
    <h2>  _defaults.py </h2>
</a>

Стандартные настройки графических примитивов, которые есть в этом модуле:
```
DEFAULT_USED_EVENTS: Tuple[str] - события, которые используются

DEFAULT_FIRST_COLOR: str - основной цвет или цвет обводки для графического примитива
DEFAULT_SECOND_COLOR: (None, str) - дополнительный цвет (цвет заливки) для графического примитива
DEFAULT_BRUSH_SIZE: int - размер кисти
DEFAULT_ERASER_SIZE: int - размер ластика
DEFAULT_THICKNESS: int - ширина обводки графического примитива

DEFAULT_MOUSE_SPEED: int - скорость передвижения объектов на слое (canvas'e)

DEFAULT_CANVAS_W: int - ширина слоя (canvas'a)
DEFAULT_CANVAS_H: int - высота слоя (canvas'a)
DEFAULT_CANVAS_BG: str - заливка слоя (canvas'a)
```

***

<a name="custom_objects">
    <h2> _custom_objects.py </h2>
</a>

``` 
CustomCanvas(tkinter.Canvas) - для того, чтобы не портить canvas из моудля tkinter создадим класс с расширенными полями и методами
        
      Поля:
            * old_point: None or Tuple[int] - временное хранилище прошлых координат точки
            * obj_oval: None or Oval - временное хранилище эллипса
            * obj_line: None or Line - временное хранилище прямой (отрезка)
            * obj_rectangle: None or Rectangle - временное хранилище прямоугольника
            * line_sequences: list - хранение последовательности линий
            * obj_storage: dict - хранилище графических примитивов на слое (canvas'e)
            * obj_tag: None or str - временное хранилище tag'ов объектов, на которые нажимает пользователь
```

***

### `_basic.py`
Хранит методы, которые используются в модулях `_draw.py` и `_events.py`

_Методы класса:_
```
reset(function: Callable[..., None]) -> Callable[..., None]
transform_coords(old_coords: Tuple[int], new_coords: Tuple[int]) -> Tuple[int]
transform_line_coords(old_coords: Tuple[int], new_coords: Tuple[int]) -> Tuple[int]
detect_object(event: tkinter.Event, _custom_objetcs.CustomCanvas) -> [str, None]
```
2. **`class Draw(event: tkinter.Event, canvas: _custom_objects.CustomCanvas)`** — в этом классе прописана вся логика работы с графическими примитивами

_Методы класса:_
```
point(*, size: int = DEFAULT_SIZE, color: str = DEFAULT_FIRST_COLOR) -> None
oval(*, thickness: int = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_SECOND_COLOR, outcolor: str = DEFAULT_FIRST_COLOR) -> None
line(*, thickness: int = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_SECOND_COLOR, outcolor: str = DEFAULT_FIRST_COLOR) -> None
rectangle(*, thickness: int = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_SECOND_COLOR, outcolor: str = DEFAULT_FIRST_COLOR) -> None
move(*, mouse_speed: int = DEFAULT_MOUSE_SPEED) -> None
```
3. **`class Events(root: tkinter.Tk, used_events: Tuple[str], canvas: _custom_objects.CustomCanvas)`** — в этом классе содержатся все бинды для кнопок графического интерфейса приложения

_Методы класса:_
```
event_btnClear() -> None
event_btnBrush_Event(*, size: int = DEFAULT_SIZE, color: str = DEFAULT_FIRST_COLOR) -> None
event_btnCreateLine(*, thickness: int = DEFAULT_THICKNESS, color: str = DEFAULT_FIRST_COLOR) -> None
event_btnCreateOval(*, thickness: int = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_SECOND_COLOR, outcolor: str = DEFAULT_FIRST_COLOR) -> None
event_btnCreateRectangle(*, thickness: int = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_SECOND_COLOR, outcolor: str = DEFAULT_FIRST_COLOR) -> None
event_undo() -> None
event_move(*, mouse_speed: int = DEFAULT_MOUSE_SPEED) -> None
```

<sub>  Последнее обновление: 7.11.2020 </sub>