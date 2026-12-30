<p align="center">
  <img width="100%" src="assets/banner.svg" alt="ToDoList — Список дел с сортировкой по статусу" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++17" />
  <img src="https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white" alt="Qt" />
  <img src="https://img.shields.io/badge/qmake-243b55?style=flat-square" alt="qmake" />
  <img src="https://img.shields.io/badge/MIT-6e7681?style=flat-square" alt="MIT" />
</p>

Список дел на один сеанс работы. Можно набросать несколько задач, отмечать готовые и поднимать наверх то, что осталось сделать. Окно оформлено в тёмных тонах. После закрытия приложения список не сохраняется.

## Сборка и проверка

Откройте [to_do_list.pro](to_do_list.pro) в Qt Creator. Выберите настольный комплект Qt с модулем Widgets и компилятором C++17, затем нажмите «Запустить». Проект собирается через qmake.

1. Дважды добавьте задачу «Проверить сборку». Отметьте только первую строку.
2. Нажмите кнопку сортировки внизу справа. Сначала наверху окажется невыполненная задача, после второго нажатия — выполненная.
3. Выберите одну из двух строк и нажмите «Удалить». Вторая останется в списке.

## Как различаются одинаковые задачи

В [performSort](mainwindow.cpp#L130-L151) у каждой строки есть пара значений: текст и состояние флажка. При перестроении списка отметка возвращается к своей строке, даже если названия совпадают. Порядок внутри одной группы статусов не гарантирован.

[Лицензия MIT](LICENSE)

---

<p align="center">
  <a href="https://github.com/SlyqeN">← Все проекты в профиле @SlyqeN</a>
</p>
