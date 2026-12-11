# AI_Animated-New-Year-Postcard
An animated New Year postcard of Russia: a time-zone map across which the New Year travels from east to west.

<div id="header" align="center">
<img src="https://cdn1.tenchat.ru/static/vbc-gostinder/2025-05-19/f3d592c4-6f18-4095-8b73-f6d89e8c3f58.png?width=1004&height=525&fmt=webp" title="Cursor" width="133" height="70"/>&nbsp;
</div>
<br>

Новогодняя анимированная открытка России: карта часовых поясов, по которой Новый год идёт с востока на запад. Анимация вместе с мелодией запускается нажатием кнопки **Play**

--> [New-Year-Postcard](https://elenatratsevskaya.github.io/AI_Animated-New-Year-Postcard/)

Открытка собрана как один файл `открытка.html`. Лист 16:9, палитра Enchanted Forest. Пояса загораются по очереди, города вспыхивают и оседают, строка таблицы подсвечивается вместе со своим регионом. Карту можно нажать: повторный щелчок по той же области снимает выделение. Над таблицей — московское время пояса, под ней пометка, что карта интерактивная.
<br><br>
Один проход карты длится 31 секунду: пауза 0,8 с, затем 11 поясов по 2,65 с (заливка 1,75 с и пауза 0,9 с) и поклон в конце 1 с.
<br>
Мелодия при этом 2 минуты 20 секунд и идёт по кругу.

--> [Палитра](https://coolors.co/palette/ef233c-d5f2e3-73ba9b-003e1f-d90429)

## Как смотреть

Откройте `открытка.html` в браузере.

## Скриншоты
<img width="1681" height="913" alt="91" src="https://github.com/user-attachments/assets/51784502-3e10-41b7-9b01-eb17370fb28d" />
<br><br>
<img width="1708" height="910" alt="92" src="https://github.com/user-attachments/assets/d7341346-1f56-4c91-b222-2cc32cfa49b5" />
<br><br>
<img width="1711" height="914" alt="93" src="https://github.com/user-attachments/assets/fc66a49c-0818-429e-958e-40b44f233543" />
<br><br>

## Источники и порядок сборки

Генератор — _build/build_card.py. Контуры регионов он читает из _build/src.json, гирлянду — из 005.png и 006.png. Часовые пояса записаны в самом генераторе. Шрифты берутся из Windows и вкладываются в HTML.
```
python _build/build_card.py
```

Скрипт перезаписывает `открытка.html` и сам завершается. Отдельный сервер для просмотра не нужен.
