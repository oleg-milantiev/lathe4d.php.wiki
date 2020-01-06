## [Начало](home) >> Пример использования

PHP последовательность обработки детали: [example.php](https://github.com/oleg-milantiev/lathe4d.php/blob/master/examples/example.php). Сгенерённый G-Code: [example.nc](https://github.com/oleg-milantiev/lathe4d.php/blob/master/examples/example.nc)

Из заготовки D36 точится такая деталь:

![](https://github.com/oleg-milantiev/lathe4d.php/blob/master/wiki/example-drawing.jpg)

* цилиндр до D17 на всю длину;
* цилиндр 0..18 D14.9 под М15 резьбу слева;
* цилиндр 30..48 D14.9 под М15 резьбу справа;
* резьба M15x1.5 слева, Y[0..17]. Миллиметр не доходя, чтобы бортик не съесть гравёром;
* такая же резьба справа, Y[31..48]. Миллиметр не доходя до бортика;
* обрез заготовки справа;
* обрез детали слева.

Часть (без резьбы) на видео:
https://www.youtube.com/watch?v=HD3xIOiyRag
