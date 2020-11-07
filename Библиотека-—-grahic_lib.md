## В библиотеке содержится три модуля:
1. **`_custom_objects.py`** — модуль с настраиваемыми объектами
1. **`_defaults.py`** — модуль, который хранит стандартные настройки объектов
1. **`_graphic_primitives.py`** — основной модуль, в котором прописана всё логика работы с объектами

***

## `_custom_objects.py`
``` 
CustomCanvas(tkinter.Canvas) - для того, чтобы не портить canvas из моудля tkinter создадим класс с расширенными полями и методами
        
      Поля:
            * old_point: None or Tuple[int] - временное хранилище прошлых координат точки
            * obj_oval: None or Oval - временное хранилище эллипса
            * obj_line: None or Line - временное хранилище прямой (отрезка)
            * obj_rectangle: None or Rectangle - временное хранилище прямоугольника
            * obj_storage: dict - хранилище графических примитивов на слое (canvas'e)
            * obj_tag: None or str - временное хранилище tag'ов объектов, на которые нажимает пользователь
```

***

## `_defaults.py`
Стандартные настройки, которые есть в этом модуле:
```
DEFAULT_USED_EVENTS - события, которые используются

DEFAULT_FIRST_COLOR - основной цвет или цвет обводки для графического примитива
DEFAULT_SECOND_COLOR - дополнительный цвет (цвет заливки) для графического примитива
DEFAULT_SIZE - размер кисти
DEFAULT_THICKNESS - ширина обводки графического примитива

DEFAULT_MOUSE_SPEED - скорость передвижения объектов на слое (canvas'e)

DEFAULT_CANVAS_W - ширина слоя (canvas'a)
DEFAULT_CANVAS_H - высота слоя (canvas'a)
DEFAULT_CANVAS_BG - заливка слоя (canvas'a)
```

***

## `_graphic_primitives.py`
Структуру этого модуля можно разделить на несколько частей:\
1. **`class Basic`** — в основном хранит статические методы, которые используются в классах `Draw` и `Events`

_Методы класса:_
```
reset(function: Callable[..., None]) -> Callable[..., None]
transform_coords(old_coords: Tuple[int], new_coords: Tuple[int]) -> Tuple[int]
transform_line_coords(old_coords: Tuple[int], new_coords: Tuple[int]) -> Tuple[int]
detect_object(event: tkinter.Event, _custom_objetcs.CustomCanvas) -> [str, None]
```
1. **`class Draw(event: tkinter.Event, canvas: _custom_objects.CustomCanvas)`** — в этом классе прописана вся логика работы с графическими примитивами

_Методы класса:_
```
point(*, size: int = DEFAULT_SIZE, color: str = DEFAULT_FIRST_COLOR) -> None
oval(*, thickness: int = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_SECOND_COLOR, outcolor: str = DEFAULT_FIRST_COLOR) -> None
line(*, thickness: int = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_SECOND_COLOR, outcolor: str = DEFAULT_FIRST_COLOR) -> None
rectangle(*, thickness: int = DEFAULT_THICKNESS, bgcolor: str = DEFAULT_SECOND_COLOR, outcolor: str = DEFAULT_FIRST_COLOR) -> None
move(*, mouse_speed: int = DEFAULT_MOUSE_SPEED) -> None
```
1. **`class Events(root: tkinter.Tk, used_events: Tuple[str], canvas: _custom_objects.CustomCanvas)`** — в этом классе содержатся все бинды для кнопок графического интерфейса приложения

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