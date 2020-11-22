<a id="start">
    <h1> В библиотеке содержатся следующие модули: </h1>
</a>

1. [**`__init__.py`**](#init) — инициализирует графическое ядро
1. [**`_graphic_core.py`**](#graphic_core) — графическое ядро для работы с примитивами
1. [**`_defaults.py`**](#defaults) — хранит стандартные настройки графических примитивов
1. [**`_custom_objects.py`**](#custom_objects) — содержит новые настраиваемые объекты
1. [**`_basic.py`**](#basic) — описаны базовые функции для реализации графических примитивов
1. [**`_draw.py`**](#draw) — содержит все методы с логикой работы графических объектов
1. [**`_events.py`**](#events) — содержит все события для работы с окном

***

<h2> Архитектура библиотеки </h2>

<p align="center">
  <img src='https://www.linkpicture.com/q/Структура-graphic_lib.png' type='image'>
</p>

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

<a name="graphic_core">
    <h2>  _graphic_core.py </h2>
</a>

Графическое ядро для работы с примитивами:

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
DEFAULT_CHANGE_COLOR - цвет графического примитива при его смене на прошлый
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
            * start_point: None or Tuple[int, int] - хранит начальную точку для многоугольников
            * obj_tag: None or str - временное хранилище tag'ов объектов, на которые нажимает пользователь
            * hover: bool - хранит логическое значение, находится ли курсор над canvas'ом или нет
```

***

<a name="basic">
    <h2> _basic.py </h2>
</a>

Хранит методы, которые используются в модулях [**`_draw.py`**](#draw) и [**`_events.py`**](#events)

Методы:
```
point_min_x(points: Iterable) -> int - ищет минимальную абсциссу из списка координат points координату 
point_max_x(points: Iterable) -> int - ищет максимальную абсциссу из списка координат points координату 
point_min_y(points: Iterable) -> int - ищет минимальную ординату из списка координат points координату 
point_max_y(points: Iterable) -> int - ищет максимальную ординату из списка координат points координату 
reset(function: Callable[..., None]) -> Callable[..., None] - декоратор, который очищает бинды и удаляет "старые точки" графических примитивов
transform_coords(old_coords: Tuple[int, int], new_coords: Tuple[int, int]) -> Tuple[int, int] - переводит координаты прямоугольного объекта в квадратные
transform_line_coords(old_coords: Tuple[int, int], new_coords: Tuple[int, int]) -> Tuple[int, int] - переводит координаты линии в вертикальное или горизонтальное положение
transform_line_sequence(point_storage: Iterable) -> Tuple[(int, float), (int, float), (int, float), (int, float)] - находит координаты прямоугольника, который описывает последовательность прямых
detect_object(event: tkinter.Event, _custom_objetcs.CustomCanvas) -> [str, None] - определяет tag объекта, на который нажимает пользователь
```

***

<a name="draw">
    <h2> _draw.py </h2>
</a>

В классе **`Draw`** прописана вся логика работы с графическими примитивами

```
class Draw:
    __init__(self, event: Event, canvas: CustomCanvas) -> None - инициализация класса
    point(self, *, size: int = DEFAULT_BRUSH_SIZE, color: str = DEFAULT_FIRST_COLOR, eraser: bool = False, debug_mode: bool = False) -> None - рисует точку на месте курсора
    line(self, *, thickness: int = DEFAULT_THICKNESS, color: str = DEFAULT_FIRST_COLOR) -> None - рисует линию по заданным точкам
    oval(self, *, thickness: int = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_FIRST_COLOR, outcolor: str = DEFAULT_SECOND_COLOR) -> None - рисует эллипс по заданным точкам
    rectangle(self, *, thickness: int = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_FIRST_COLOR, outcolor: str = DEFAULT_SECOND_COLOR) -> None - рисует прямоугольник по заданным точкам
    polygon(self, *, thickness: int = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_SECOND_COLOR, outcolor: str = DEFAULT_FIRST_COLOR) -> None - рисует многоугольник (последовательность линий) по заданным точкам
    move(self, *, mouse_speed: int =  DEFAULT_MOUSE_SPEED) -> None - двигает объекты на canvas'e (слое)
    fill_objects(self, *, color: str = DEFAULT_CHANGE_COLOR) -> None - заливка объекта на canvas'е (слое)
    quick_eraser(self) -> None - 'быстрый' ластик (за одно касание удаляет графический примитив)
    on_canvas(self) -> None - проверяет находится ли курсор на canvas'е (слое) или нет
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

<sub> 🚧 Последнее обновление: 21.11.2020 </sub>

<p align="center">
    <a href="#start"> <b> В начало </b> </a>
</p>
