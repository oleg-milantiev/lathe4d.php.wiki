## [Начало](home) >> Установка

### Windows

Очень простая установка. Лишь несколько простых шагов:

#### Установке PHP интерпретатора

Для этого идём на [страницу загрузки PHP под винду](https://windows.php.net/download). В разделе "VC15 x64 Thread Safe" для 64-бит винды или "VC15 x86 Thread Safe" для 32-бит windows, ищем Zip (первый в списке). Качаем, разворачиваем в любую папку на диске. Например, у меня, C:\PORTABLE\php.

#### Копирование библиотеки

Лучше всего, через git, командой git clone. Не знакомы с git? Не беда, просто скачайте файл [lathe4d.php](https://raw.githubusercontent.com/oleg-milantiev/lathe4d.php/master/lathe4d.php) в любое место на диске. Например, в C:\PORTABLE\php\lib.
Использование git лучше только в плане последующих простых обновлений командой git pull.

#### Запуск

Я запускаю отредактированный PHP из-под Far Manager. При первом запуске винда спрашивает, что делать с неизвестным ей *php файлом. Прошу её запускать батник [php-far.cmd](https://github.com/oleg-milantiev/lathe4d.php/blob/master/php-far.cmd) (идёт в комплекте с lathe4d.php).

Просто запуск файла (например, [example.php](https://github.com/oleg-milantiev/lathe4d.php/blob/master/examples/example.php), идущего в комплекте с lathe4d.php) выведет G-Code на экран. Если нужно сохранить код в файл, то запускаем так:

example.php > file.nc

Весь вывод на экран при этом будет сохранён в файле file.nc.
