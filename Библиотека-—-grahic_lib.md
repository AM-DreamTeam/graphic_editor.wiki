<a id="start">
    <h1> В библиотеке содержатся следующие модули: </h1>
</a>

1. [**`__init__.py`**](#init) — инициализирует графическое ядро
1. [**`_graphic_core.py`**](#graphic_core) — графическое ядро для работы с примитивами
1. [**`_basic.py`**](#basic) — описаны базовые функции для реализации графических примитивов
1. [**`_custom_windows.py`**](#windows) — содержит новые модальные окна
1. [**`_draw.py`**](#draw) — содержит все методы с логикой работы графических объектов
1. [**`_events.py`**](#events) — содержит все события для работы с окном

***

<a name="init">
    <h2>  __init__.py </h2>
</a>

Инициализирует графическое ядро:

```python
from . import _graphic_core

__version__ = "in developing ..."

__all__ = ["_graphic_core"]
```

***

<a name="graphic_core">
    <h2>  _graphic_core.py </h2>
</a>

Графическое ядро для работы с примитивами:

```python
from ._events import *
```

***

<a name="basic">
    <h2> _basic.py </h2>
</a>

Хранит методы, которые используются в модулях [**`_draw.py`**](#draw) и [**`_events.py`**](#events)

Методы:
```python
def point_min_x(points: Iterable) -> int - ищет минимальную абсциссу из списка координат points координату 
def point_max_x(points: Iterable) -> int - ищет максимальную абсциссу из списка координат points координату 
def point_min_y(points: Iterable) -> int - ищет минимальную ординату из списка координат points координату 
def point_max_y(points: Iterable) -> int - ищет максимальную ординату из списка координат points координату 
def reset(function: Callable[..., None]) -> Callable[..., None] - декоратор, который очищает бинды и удаляет "старые точки" графических примитивов
def transform_coords(old_coords: Tuple[int, int], new_coords: Tuple[int, int]) -> Tuple[int, int] - переводит координаты прямоугольного объекта в квадратные
def transform_line_coords(old_coords: Tuple[int, int], new_coords: Tuple[int, int]) -> Tuple[int, int] - переводит координаты линии в вертикальное или горизонтальное положение
def transform_line_sequence(point_storage: Iterable) -> Tuple[(int, float), (int, float), (int, float), (int, float)] - находит координаты прямоугольника, который описывает последовательность прямых
def detect_object(event: tkinter.Event, _custom_objetcs.CustomCanvas) -> [str, None] - определяет tag объекта, на который нажимает пользователь
def select_style(italicB: bool, boldB: bool, family: str, size: str) -> tkinter.font.Font - возвращает сформированный шрифт для текста
```

***

<a name="windows">
    <h2> _custom_windows.py </h2>
</a>

В классе **`TextSettingsWindow`** создаётся новое модальное окно для настроек текста

```python
class TextSettingsWindow(tkinter.Toplevel):
    def __init__(self, root: tkinter.Tk, *, text: str, family: str, size: str, italic: bool, bold: bool, color: str, **kwargs) -> None - инициализация класса
    def choose_color(self) -> None - подгружает модальное окно с выбором цвета и перезаписывает переменную хранения текста + меняет цвет кнопки
    def submit(self) -> None - закрывает текущее модальное окно, если всё подходит под условие выхода
    def get_data(self) -> tuple - возвращает настройки текста из модального окна
```

***

<a name="draw">
    <h2> _draw.py </h2>
</a>

В классе **`Draw`** прописана вся логика работы с графическими примитивами

```python
class Draw:
    def __init__(self, event: tkinter.Event, canvas: _custom_objects.CustomCanvas) -> None - инициализация класса
    def point(self, *, size: (int, float) = DEFAULT_BRUSH_SIZE, color: str = DEFAULT_FIRST_COLOR, debug_mode: bool = False) -> None - рисует точку на месте курсора
    def line(self, *, thickness: (int, float) = DEFAULT_THICKNESS, color: str = DEFAULT_FIRST_COLOR) -> None - рисует линию по заданным точкам
    def oval(self, *, thickness: (int, float) = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_FIRST_COLOR, outcolor: str = DEFAULT_SECOND_COLOR) -> None - рисует эллипс по заданным точкам
    def rectangle(self, *, thickness: (int, float) = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_FIRST_COLOR, outcolor: str = DEFAULT_SECOND_COLOR) -> None - рисует прямоугольник по заданным точкам
    def polygon(self, *, thickness: (int, float) = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_SECOND_COLOR, outcolor: str = DEFAULT_FIRST_COLOR) -> None - рисует многоугольник (последовательность линий) по заданным точкам
    def text_creation(self) -> None - вызывает модальное окно с настройками текста, создаёт или редактирует текст на canvas'e (слое)
    def coordinate_plane(self, *, thickness: (int, float) = DEFAULT_THICKNESS, color: str = DEFAULT_FIRST_COLOR) -> None - отрисовка двумерной координатной плоскости на canvas'е (слое)
    def move(self) -> None - двигает объекты на canvas'e (слое)
    def fill_objects(self, *, color: str = DEFAULT_CHANGE_COLOR) -> None - заливка объекта на canvas'е (слое)
    def thickness_objects(self, *, thickness: (int, float) = DEFAULT_THICKNESS) -> None - изменяет жирность обводки объекта
    def outline_color_objects(self, *, color: str = DEFAULT_CHANGE_COLOR) -> None - изменяет цвет обводки объекта
    def quick_eraser(self) -> None - 'быстрый' ластик (за одно касание удаляет графический примитив)
    def on_canvas(self) -> None - проверяет находится ли курсор на canvas'е (слое) или нет
    def undo(self) -> None - отменяет все действия, которые произвёл пользователь с графическими примитивами
```

***

<a name="events">
    <h2> _events.py </h2>
</a>

В классе **`Events`** содержатся все бинды для кнопок графического интерфейса приложения

```python
class Events:
    def__init__(self, root: tkinter.Tk, used_events: Tuple[str], canvas: _custom_objects.CustomCanvas) -> None - инициализация класса
    def event_btnClear(self) -> None - cобытие для кнопки btnClear (очищает текущий слой - canvas)
    def event_btnBrush(self, *, size: (int, float) = DEFAULT_BRUSH_SIZE, color: str = DEFAULT_FIRST_COLOR, debug_mode: bool = False) -> None - cобытие для кнопки btnBrush (рисует последовательность точек-отрезков)
    def event_btnCreateLine(self, *, thickness: (int, float) = DEFAULT_THICKNESS, color: str = DEFAULT_FIRST_COLOR) -> None - событие для кнопки btnCreateLine (рисует отрезок)
    def event_btnCreateOval(self, *, thickness: (int, float) = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_SECOND_COLOR, outcolor: str = DEFAULT_FIRST_COLOR) -> None - событие для кнопки btnCreateOval (рисует эллипс)
    def event_btnCreateRectangle(self, *, thickness: (int, float) = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_SECOND_COLOR, outcolor: str = DEFAULT_FIRST_COLOR) -> None - событие для кнопки btnCreateRectangle (рисует прямоугольник)
    def event_btnCreatePolygon(self, *, thickness: (int, float) = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_SECOND_COLOR, outcolor: str = DEFAULT_FIRST_COLOR) -> None - событие для кнопки btnCreatePolygon (рисует многоугольник)
    def event_btnCreateText(self) -> None - событие для кнопки btnCreateText (рисует многоугольник)
    def event_btnCreateVector(self, *, thickness: (int, float) = DEFAULT_THICKNESS, color: str = DEFAULT_FIRST_COLOR) -> None - событие для кнопки btnCreateVector (рисует вектор)
    def event_btnCreateCoordinatePlane(self, *, thickness: (int, float) = DEFAULT_THICKNESS, color: str = DEFAULT_FIRST_COLOR) -> None - событие для кнопки btnCreateCoordinatePlane (рисует двумерную координатную плоскость)
    def event_undo(self) -> None - событие для бинда отмены действия (Ctrl-z)
    def event_move(self) -> None - событие для кнопки btnMove (передвижение графических примитивов)
    def event_btnFill(self, *, color: str = DEFAULT_CHANGE_COLOR) -> None - событие для кнопки btnFill (заливка)
    def event_btnThickness(self, *, thickness: (int, float) = DEFAULT_THICKNESS) -> None - событие для кнопки btnThickness (изменение толщины обводки)
    def event_btnOutlineColor(self, *, color: str = DEFAULT_CHANGE_COLOR) -> None - событие для кнопки btnOutlineColor (изменение цвета обводки)
    def event_btnQuickEraser(self) -> None - событие для кнопки btnQuickEraser ('быстрый' ластик)
    def event_onCanvas(self) -> None - событие для canvas'a (трекает находится ли курсор над canvas'ом или нет)
```

<sub> 🚧 Последнее обновление: 8.12.2020 </sub>

<p align="center">
    <a href="#start"> <b> В начало </b> </a>
</p>
