# pavelhirys.github.io

Портфолио Pavel Hirys, Lead / Senior Game Designer. Сайт: https://pavelhirys.github.io

## Как устроен сайт

Сборки нет. Каждая страница — готовый HTML-файл со своими стилями и скриптами внутри.
Чтобы что-то поменять, правьте нужный `.html` и сохраняйте (commit). Через 1–2 минуты GitHub Pages обновит сайт.

| Файл | Что это |
|---|---|
| `index.html` | Главная: hero, Selected work (3 featured-проекта), More projects, Career log, контакты |
| `war-robots-frontiers.html` | Готовый кейс War Robots: Frontiers — My role, этапы работы над фичей, 10 фич со скриншотами |
| `world-of-tanks.html`, `order-of-war.html`, `operation-bagration.html`, `clockmaker.html`, `roomscapes.html`, `cradle-of-empire.html`, `iron-conquest.html`, `a-farewell-to-dragons.html`, `great-battles-normandy.html`, `great-battles-tobruk.html` | Страницы остальных проектов. Пока не дописаны и закрыты с главной (см. ниже) |
| `commander-tree.html` | Скрытая страница: интерактивный мокап дерева талантов для тестового задания. Ссылок на неё нет, поисковикам запрещено индексировать (`noindex`) |
| `images/` | Все картинки сайта |

## Закрытые проекты

На главной карточки недописанных проектов показываются, но не открываются: у них класс `locked`,
адрес страницы хранится в `data-href`, а вместо кнопки стоит «Case study coming soon».

Чтобы открыть проект (пример для World of Tanks):

- Featured-карточка: `<div class="feature-card locked" data-href="world-of-tanks.html">` → `<a class="feature-card" href="world-of-tanks.html">`,
  закрывающий `</div>` этой карточки → `</a>`, а `<span class="fc-cta soon">Case study coming soon</span>` → `<span class="fc-cta">View project <i>→</i></span>`.
- Обычная карточка: `<div class="proj locked" data-href="clockmaker.html">` → `<a class="proj link" href="clockmaker.html">`,
  закрывающий `</div>` → `</a>`, а `<span class="more soon">Case study coming soon</span>` → `<span class="more">Read case study →</span>`.

## Картинки

Имена файлов — маленькими латинскими буквами, формат `.jpg`. Ширина до 1920 px, вес лучше до 300–500 КБ.

| Что | Имя файла |
|---|---|
| Обложка карточки на главной | `images/<проект>-cover.jpg` |
| Большая картинка вверху страницы проекта | `images/<проект>-keyart.jpg` (пока её нет, показывается обложка) |
| Скриншоты фич на странице War Robots | `images/wrf-<фича>-01.jpg`, `-02` и т. д. |
| Скриншоты на страницах других проектов | `images/<проект>-<фича>-1.jpg`, `-2`, `-3` |

`<проект>` — имя файла страницы без `.html`, например `iron-conquest`.

## Серые подсказки

Текст с классом `todo` (серый курсив) — подсказки, что дописать. Перед отправкой ссылки их стоит заполнить или удалить.

## Как править

- **Через Claude:** в чате с подключённым GitHub попросить поправить репозиторий `pavelhirys/pavelhirys.github.io`.
- **Прямо на GitHub:** открыть файл, нажать карандаш (Edit), поправить, нажать Commit changes.
- **Резервная копия:** на странице репозитория Code → Download ZIP.
