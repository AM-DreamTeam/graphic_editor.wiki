<a id="start">
    <h1> В библиотеке содержатся следующие модули: </h1>
</a>

1. [**`__init__.py`**](#init) — инициализирует графическое ядро для работы с изображениями
2. [**`_image_core.py`**](#_image_core) — графическое ядро для работы с изображениями
3. [**`_image_processing.py`**](#_image_processing) — содержит все методы для работы с изображениями
***

<a name="init">
    <h2>  __init__.py </h2>
</a>

Инициализирует графическое ядро:

```diff
from . import _image_core

!~ __version__ = "in developing ..." ~!

__all__ = ["_image_core"]
```

***

<a name="image_core">
    <h2>  _image_core.py </h2>
</a>

Графическое ядро для работы с примитивами:

```
from . import _image_processing
```

***
<a name="events">
    <h2> _events.py </h2>
</a>

В классе **`Events`** содержатся все бинды для кнопок графического интерфейса приложения

```
class Events:
    __init__(self, root: Tk, used_events: Tuple[str], canvas: CustomCanvas) -> None - инициализация класса
    event_btnClear(self) -> None - cобытие для кнопки btnClear (очищает текущий слой - canvas)
    event_btnBrush(self, *, size: int = DEFAULT_BRUSH_SIZE, color: str = DEFAULT_FIRST_COLOR, debug_mode: bool = False) -> None - cобытие для кнопки btnBrush (рисует посладовательность точек-отрезков)
    event_btnCreateLine(self, *, thickness: int = DEFAULT_THICKNESS, color: str = DEFAULT_FIRST_COLOR) -> None - событие для кнопки btnCreateLine (рисует отрезок)
    event_btnCreateOval(self, *, thickness: int = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_SECOND_COLOR, outcolor: str = DEFAULT_FIRST_COLOR) -> None - событие для кнопки btnCreateOval (рисует эллипс)
    event_btnCreateRectangle(self, *, thickness: int = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_SECOND_COLOR, outcolor: str = DEFAULT_FIRST_COLOR) -> None - событие для кнопки btnCreateRectangle (рисует прямоугольник)
    event_btnCreatePolygon(self, *, thickness: int = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_SECOND_COLOR, outcolor: str = DEFAULT_FIRST_COLOR) -> None - событие для кнопки btnCreatePolygon
    event_undo(self) -> None - событие для бинда отмены действия (Ctrl-z)
    event_move(self, *, mouse_speed: int = DEFAULT_MOUSE_SPEED) -> None - событие для кнопки btnMove (передвижение графических примитивов)
    event_btnEraser(self, *, size: int = DEFAULT_ERASER_SIZE) -> None - событе для кнопки btnEraser (ластик)
    event_btnFill(self, *, color: str = DEFAULT_CHANGE_COLOR) -> None - событие для кнопки btnFill (заливка)
    event_btnQuickEraser(self) -> None - событие для кнопки btnQuickEraser ('быстрый' ластик)
    event_onCanvas(self) -> None - событие для canvas'a (трекает находится ли курсор над canvas'ом или нет)
```

<sub> 🚧 Последнее обновление: 22.11.2020 </sub>

<p align="center">
    <a href="#start"> <b> В начало </b> </a>
</p>
