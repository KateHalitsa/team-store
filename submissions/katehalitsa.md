# Сдача: Katerina Halitsa (KateHalitsa)

## Участники

- **Я:** Katerina Halitsa ([KateHalitsa](https://github.com/KateHalitsa))
- **Напарник:** Alena Danilchenko ([anelka777](https://github.com/anelka777))

## О проекте

**Evergreen Christmas Store** — небольшой онлайн-магазин рождественских подарков: каталог с поиском, фильтрами и сортировкой, корзина с промокодом `SALE10` (скидка 10%). Страницы: About Us, Shop, Cart и 404, роутер на History API работает без перезагрузки страницы. Корзина сохраняется в `localStorage`, вёрстка адаптивная.

**Стек:** TypeScript, Vite, Vitest, ESLint, Prettier, Husky, lint-staged. Деплой: Netlify. CI: GitHub Actions.

## Мой вклад

**Настройка проекта**

- Подготовка приложения и создание Vite проекта
- Добавила черновой тип и данные для подарков
- Настройка автоматической проверки

**Каталог товаров**
- Добавила карточки товаров
- Реализовала пагинацию в качестве кнопки "More", которая добавляет следующие 6 карточек, благодаря каррированой функции в`src\components\AddCards\AddCards.ts`
- Адабтивная верстка для данной страницы

**Поиск, фильтры и сортировка**
- *Поиск:* поле находит товары по части названия, без учёта регистра. Пустая строка показывает все товары, подходящие под остальные фильтры.
- *Категория:* можно выбрать одну категорию или «Все категории».
- *Цена:* поля «От» и «До» ограничивают диапазон включительно; пустая граница не применяется.
- *Сортировка:* исходный порядок, цена по возрастанию и по убыванию.
- Поиск, категория и диапазон цены действуют одновременно, сортировка применяется к результату. Если ничего не найдено, показывает сообщение. Кнопка сброса возвращает исходные значения фильтров и сортировки.

<img src="./screenshots/catalog-max.png" alt="Каталог на полном экране" width="600">

*Каталог на полном экране*

<img src="./screenshots/catalog-min.png" alt="Каталог на экране < 660px" width="600">

*Каталог на экране < 660px*


**Документация и процесс**

- Работала по командному процессу: задачи в Jira, ветки по шаблону `тип/логин/описание`, изменения через Pull Request.
- Проводила код-ревью Pull Request напарника.

<img src="./screenshots/Jira.png" alt="Доска задач в Jira" width="600">

*Доска задач в Jira.*

<img src="./screenshots/Review.png" alt="Моё ревью Pull Request напарника" width="600">

*Моё ревью Pull Request Alena.*

## Ссылки

- **Деплой:** [App link](https://evergreen-christmas-store.netlify.app)
- **Репозиторий:** [GitHub Repo link](https://github.com/KateHalitsa/team-store)
- **README:** [README link](https://github.com/KateHalitsa/team-store/blob/main/README.md)
- **Доска задач:** [Jira link](https://katehalitsa.atlassian.net/jira/software/projects/KAN/boards/2?filter=&groupBy=none)
- **Моё интервью:** [Video link](https://drive.google.com/file/d/1Gq5UtZ9P6fv9VPCSQvvZmY40Dp_HnlIe/view?usp=sharing)