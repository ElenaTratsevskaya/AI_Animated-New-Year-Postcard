# AI_Animated-New-Year-Postcard
An animated New Year postcard of Russia: a time-zone map across which the New Year travels from east to west.

<div id="header" align="center">
<img src="https://cdn1.tenchat.ru/static/vbc-gostinder/2025-05-19/f3d592c4-6f18-4095-8b73-f6d89e8c3f58.png?width=1004&height=525&fmt=webp" title="Cursor" width="133" height="70"/>&nbsp;
</div>
<br>

Новогодняя анимированная открытка России: карта часовых поясов, по которой Новый год идёт с востока на запад.

--> [New-Year-Postcard](https://elenatratsevskaya.github.io/AI_Animated-New-Year-Postcard/)

Открытка собрана как один файл `открытка.html`. Лист 16:9, палитра Enchanted Forest. Пояса загораются по очереди, города вспыхивают и оседают, строка таблицы подсвечивается вместе со своим регионом. Карту можно нажать: повторный щелчок по той же области снимает выделение. Над таблицей — московское время пояса, под ней пометка, что карта интерактивная.

--> [Палитра](https://coolors.co/palette/ef233c-d5f2e3-73ba9b-003e1f-d90429)

## Как смотреть

Откройте `открытка.html` в браузере.

## Скриншоты
<img width="1751" height="912" alt="75" src="https://github.com/user-attachments/assets/90ce1176-2559-4c91-863c-4e426205095d" />
<br><br>
<img width="1743" height="908" alt="71" src="https://github.com/user-attachments/assets/3ee88357-e07d-4ba2-ab1e-936eb0944135" />
<br><br>
<img width="1763" height="913" alt="72" src="https://github.com/user-attachments/assets/dc7c576b-8e9a-4c21-ad5c-32f41cd15351" />
<br><br>

## Источники и порядок сборки

Генератор — _build/build_card.py. Контуры регионов он читает из _build/src.json, гирлянду — из 005.png и 006.png. Часовые пояса записаны в самом генераторе. Шрифты берутся из Windows и вкладываются в HTML.
```
python _build/build_card.py
```

Скрипт перезаписывает `открытка.html` и сам завершается. Отдельный сервер для просмотра не нужен.
