<a id="start">
    <h1> В ядре содержатся следующие модули: </h1>
</a>

> По сути **`core`** является связующим интерфейсом между библиотекой для работы с графическими примитивами (**`graphic_lib`**) и библиотекой для работы с изображениями (**`image_lib`**)

1. [**`__init__.py`**](#init) — инициализирует ядро
1. [**`_core.py`**](#core) — ядро для работы с примитивами и с изображениями
1. [**`_defaults.py`**](#defaults) — хранит стандартные настройки объектов
1. [**`_custom_objects.py`**](#custom_objects) — содержит новые настраиваемые объекты
1. [**`_tooltip.py`**](#tooltip) — содержит все необходимые объекты для работы с всплывающими подсказками

***

<a name="init">
    <h2> __init__.py </h2>
</a>

Инициализирует ядро:

```python
from . import core

__version__ = "0.0.1"

__all__ = ["core"]
```

***

<a name="core">
    <h2> _core.py </h2>
</a>

Ядро для работы с примитивами и изображениями:

```python
from .image_lib._image_core import *
from .graphic_lib._graphic_core import *
from ._custom_objects import *
from ._defaults import *
from ._tooltip import *
```

***

<a name="defaults">
    <h2> _defaults.py </h2>
</a>

Стандартные настройки графических примитивов и изображений, которые создаёт пользователь:

*Часть настроек* **`graphic_lib`**:

```python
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

```python
DEFAULT_FILTERS_1 = [
                    "Размытие",
                    "Размытие",
                    "Контур",
                    "Резкость",
                    "Рельеф",
                    "Выделение краев",
                    "Сглаживание"
                    ] - список фильтров первой группы

DEFAULT_FILTERS_2 = [
                    "Насыщенность",
                    "Насыщенность",
                    "Контрастность",
                    "Яркость",
                    "Острота"
                    ] - список фильтров второй группы

DEFAULT_FILTERS_3 = [
                    "Негатив",
                    "Негатив",
                    "Оттенки серого",
                    "Соляризация"
                    ] - список фильтров третьей группы
```

***

<a name="custom_objects">
    <h2> _custom_objects.py </h2>
</a>

Настраиваемые объекты для удобной совместной работы всех библиотек:

```python
class CustomCanvas(tkinter.Canvas) - для того, чтобы не портить canvas из моудля tkinter создадим класс с расширенными полями и методами
    def __init__(self, *args, **kwargs) -> None: - инициализация
        super().__init__(*args, **kwargs)
        self.old_point: (None, Tuple[int, int]) - временное хранилище прошлых координат точки
        self.obj_oval: (None, int) - временное хранилище эллипса
        self.obj_line: (None, int) - временное хранилище прямой (отрезка)
        self.obj_rectangle: (None, int) - временное хранилище прямоугольника
        self.obj_horizontal_axis = (None, int) - временное хранилище для горизонтальной оси
        self.obj_vertical_axis = (None, int) - временное хранилище для вертиальной оси
        self.line_sequences: list - хранение последовательности линий
        self.obj_storage: dict - хранилище графических примитивов на слое (canvas'e)
        self.modified_objs: list - хранит список тэгов изменённых объектов
        self.start_point: (None, Tuple[int, int]) - хранит начальную точку для многоугольников
        self.obj_tag: (None, str) - временное хранилище tag'ов объектов, на которые нажимает пользователь
        self.hover: bool - хранит логическое значение, находится ли курсор над canvas'ом или нет
        self.img: dict - словарь для хранения информации о холстах
        self.undo: list - список для хранения метод с каким из двух типов объектов мы работали (с графическими примитивами или с фото)
        self.saveQ: bool - хранит логическое значение, сохранены ли последние изменения или нет


class NotebookTabs(tkinter.ttk.Notebook): - класс, в котором реализованы методы закрытия и восстановления вкладок виджета tkinter.ttk.Notebook
    def __init__(self, *args, **kwargs): - инициализация
        super().__init__(*args, **kwargs)
        self._active: int - хранит id владки, которая сейчас открыта
        self._closed_tabs: list - список закрытых вкладок

    def on_close_press(self, event: tkinter.Event) -> None - фиксирование нажатия кнопки закрытия вкладки
    def on_close_release(self, event: tkinter.Event) -> None - закрытие вкладки 
    def reestablish_tab(self) -> None - восстановление последней закрытой вкладки
    def __initialize_custom_style(self) -> None - придание "стиля"


class CustomNotebook(tkinter.ttk.NotebookTabs): - класс, в котором реализованы методы создания новой вкладки с установленных на ней холстом, а также переключения между ними и переинициализации ядер обработки (image_core и grahic_core)
    def __init__(self, root: tkinter.Tk, **kwargs) -> None: - инициализация
        super().__init__(**kwargs)
        self._count: int - количество слоёв (canavas'ов)
        self.root: tkinter.Tk - главное окно
        self.image_processing: _image_processing.Img - ядро для работы с изображениями
        self.events: _events.Events - ядро для работы с графическими примитивами
        self._canvases: list - список слоёв (canavas'ов)

    def create_new_canvas(self) -> None - создание новой рабочей поверхности (вкладки)
    def select_curr_tab(self, event: tkinter.Event) -> None - выбор другой вкладки и переинициализация ядер обработки
    def undo(self, event: Event) -> None - событие отмены действия
    def save_q(self) -> bool - проверяет, есть ли несохраненные данные
    def save_canvas(self) -> None - сохраняет изображение с холста и меняет значение текстовых полей
    def set_save_label(self) -> None - изменяет значение текстового поля (save_label)
```

***

<a name="tooltip">
    <h2> _tooltip.py </h2>
</a>

Настраиваемые объекты для удобной работы с всплывающими подсказкам:

```python
class ToolTipBase:
    def __init__(self, button: tkinter.Button) -> None: ...
    def enter(self, event: Event) -> None - событие наведения мыши на кнопку
    def leave(self, event: Event) -> None - событие покидания мыши кнопки
    def schedule(self) -> None - задержка при наведении мыши (анимация наведения мыши)
    def unschedule(self) -> None

    def showtip(self) -> None - показывает подсказку
    def showcontents(self, text: str) -> None - создаёт и упаковывает tkinter.Label (подсказку)
    def hidetip(self) -> None - уничтожает tkinter.Label (подсказку)

class ToolTip(ToolTipBase):
    def __init__(self, button, text):
        ToolTipBase.__init__(self, button)
        ...
    def showcontents(self, text: str) - задаёт текст tkinter.Label (подсказку)


class ListboxToolTip(ToolTipBase):
    def __init__(self, button, items):
        ToolTipBase.__init__(self, button)
        ...
    def showcontents(self, text: str) -> None
```

<sub> 🚧 Последнее обновление: 19.12.2020 </sub>

<p align="center">
    <a href="#start"> <b> В начало </b> </a>
</p>