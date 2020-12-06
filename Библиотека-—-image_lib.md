<a id="start">
    <h1> В библиотеке содержатся следующие модули: </h1>
</a>

1. [**`__init__.py`**](#init) — инициализирует графическое ядро для работы с изображениями
2. [**`_image_core.py`**](#_image_core) — графическое ядро для работы с изображениями
3. [**`_image_processing.py`**](#_image_processing) — содержит все методы для работы с изображениями
4. [**`_custom_objects.py`**](#_image_processing) — содержит новые настраиваемые объекты (к этому файлу имеют доступ как эта библиотека, так и grahic_lib)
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

<sub> 🚧 Последнее обновление: 22.11.2020 </sub>

<p align="center">
    <a href="#start"> <b> В начало </b> </a>
</p>
