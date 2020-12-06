<a id="start">
    <h1> В библиотеке содержатся следующие модули: </h1>
</a>

1. [**`__init__.py`**](#init) — инициализирует графическое ядро для работы с изображениями
2. [**`_image_core.py`**](#image_core) — графическое ядро для работы с изображениями
3. [**`_image_processing.py`**](#image_processing) — содержит все методы для работы с изображениями
4. [**`_custom_objects.py`**](#image_processing) — содержит новые настраиваемые объекты (к этому файлу имеют доступ как эта библиотека, так и grahic_lib)
4. [**`_defaults.py`**](#_defaults) — содержит названия доступным фильтров (к этому файлу имеют доступ как эта библиотека, так и grahic_lib)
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
<a name="image_processing">
    <h2> _image_processing.py </h2>
</a>


В классе **`Img`** содержатся все методы для работы с изображениями

```
class Img:
    def __init__(self, canvas: CustomCanvas) -> None: ... - инициализация класса
    def set_image(self) -> None: ... - загрузка изображения на холст
    def save_image(self) -> None: ... - сохранение изображения с холста (в том числе графических примитивов)
    def return_image(self) -> None: ... - возвращает на экран предыдущее изображение
    def grab(self, event: Event) -> None: ... - изменяет текущее положение курсора для нормальной прокрутки изображения
    def drag(self, event: Event) -> None: ... - осуществляет прокрутку холста (при зажатии ПКМ)
    def zoom(self, event: Event) -> None: ... - изменяет текущий коэффициент масштабирования для корректной работы метода redraw
    def redraw(self, direction: str = "in") -> None: ... - осуществляет приближение или отдаление изображения (в том числе графических примитивов)
    def apply_filter_1(self, f: StringVar) -> None: ... - применяет фильтры первой группы
    def apply_filter_2(self, f: StringVar, per: Scale, event: Event) -> None: ... - применяет фильтры второй группы
    def apply_filter_3(self, f: StringVar) -> None: ... - применяет фильтры третьей группы
    def apply_filter_4(self) -> None: ... - применяет четвертый фильтр
    def change_layers(self, red: Scale, green: Scale, blue: Scale, event: Event) -> None: ... - изменяет насыщенность каждого из 3 слоев: красного, зеленого или синего
    def normalize_image(self) -> None: ... - нормализует изображение 
    def append_image(self) -> None: - сохраняет изменения, внесенные после работы методов apply_filter_2 и change_layers
    def reflect_image(self, direction: str) -> None:  ... - отражает изображение по вертикали или горизонтали (без графических примитивов)
    def rotate_image(self, direction: str) -> None: ... - поворачивает изображение либо на 90, либо на 270 градусов (без графических примитивов)
```

***

<a name="custom_objects">
    <h2>  _custom_objects.py </h2>
</a>

Настраиваемые объекты для удобной совместной работы всех библиотек:

```
class CustomCanvas(Canvas): - холст, в полях которого хранится информация об объектах, которые расположены на самом холсте
    def __init__(self, *args, **kwargs) -> None:
        super().__init__(*args, **kwargs)

        " ~ graphic_lib ~ " - поля для хранения данных о графических примититвах
        self.old_point: (None, Tuple[int, int])
        self.obj_oval: (None, int)
        self.obj_line: (None, int)
        self.obj_rectangle: (None, int)
        self.obj_horizontal_axis = (None, int)
        self.obj_vertical_axis = (None, int)
        self.line_sequences: list
        self.obj_storage: dict
        self.modified_objs: list
        self.start_point: (None, Tuple[int, int])
        self.obj_tag: (None, str)
        self.hover: bool

        " ~ image_lib ~ " - словарь для хранения данных об изображениях, расположенных на холсте
        self.img: dict
        ...


class NotebookTabs(Notebook): - класс, в котором реализованы методы закрытия и восстановления вкладок виджета tkinter.ttk.Notebook
    def __init__(self, *args, **kwargs): - инициализация
        super().__init__(*args, **kwargs)
        self._active = int
        self._closed_tabs = []
        ...

    def on_close_press(self, event: Event) -> None: ... - фиксирование нажатия кнопки закрытия вкладки
    def on_close_release(self, event: Event) -> None: ... - закрытие вкладки 
    def reestablish_tab(self) -> None: ... - восстановление последней закрытой вкладки
    def __initialize_custom_style(self) -> None: ... - придание "стиля"


class CustomNotebook(NotebookTabs): - класс, в котором реализованы методы создания новой вкладки с установленных на ней холстом, а также переключения между ними и переинициализации ядер обработки (image_core и grahic_core)
    def __init__(self, root: Tk, **kwargs) -> None: - инициализация
        super().__init__(**kwargs)
        self._count: int
        self.root: Tk
        self.image_processing: Img
        self.events: Events
        self._canvases: list
        ...

    def create_new_canvas(self) -> None: ... - создание новой рабочей поверхности (вкладки)
    def select_curr_tab(self, event: Event) -> None: ... - выбор другой вкладки и переинициализация ядер обработки
```

<sub> 🚧 Последнее обновление: 06.12.2020 </sub>

<p align="center">
    <a href="#start"> <b> В начало </b> </a>
</p>
