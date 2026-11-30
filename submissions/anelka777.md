# Сдача: Alena Danilchenko (anelka777)

## Участники

- **Я:** Alena Danilchenko ([anelka777](https://github.com/anelka777))
- **Напарник:** Katerina Halitsa ([KateHalitsa](https://github.com/KateHalitsa))

## О проекте

**Evergreen Christmas Store** — небольшой онлайн-магазин рождественских подарков: каталог с поиском, фильтрами и сортировкой, корзина с промокодом `SALE10` (скидка 10%). Страницы: About Us, Shop, Cart и 404, роутер на History API работает без перезагрузки страницы. Корзина сохраняется в `localStorage`, вёрстка адаптивная.

**Стек:** TypeScript, Vite, Vitest, ESLint, Prettier, Husky, lint-staged. Деплой: Netlify. CI: GitHub Actions.

## Мой вклад

**Архитектура и основа проекта**
- Создала структуру проекта (`components`, `pages`, `features`, `router`, `styles`, `utils`), глобальные стили с CSS-переменными и страницы-заглушки, чтобы напарник мог сразу подключать свои части.

**Роутинг**
- Написала роутер на History API: навигация без перезагрузки страницы, корректная работа кнопок Back/Forward, переход на страницу 404 для неизвестных адресов.
- Покрыла роутер тестами (Vitest).

**Интерфейс**
- Header: навигация, sticky-шапка и бургер-меню для мобильных экранов.
- Страницы NotFound и About Us.
- Footer.
- Адаптивная вёрстка своих страниц и компонентов под мобильные, планшетные и десктопные экраны.

<img src="./screenshots/TABLET.png" alt="Планшетная версия, меню закрыто" width="250">
<img src="./screenshots/TABLET-open.png" alt="Планшетная версия, бургер-меню открыто" width="250">

*Планшетная версия: Header с бургер-меню (закрыто и открыто).*

<img src="./screenshots/Not-found.png" alt="Страница 404" width="400">

*Страница 404 для несуществующего адреса.*

<img src="./screenshots/ABOUT-1.png" alt="About Us, верх страницы" width="300">
<img src="./screenshots/ABOUT-2.png" alt="About Us, середина страницы" width="300">
<img src="./screenshots/ABOUT-3.png" alt="About Us, низ страницы с Footer" width="300">

*Страница About Us целиком: верх, середина и низ с Footer.*

**Корзина (страница Cart)**
- Изменение количества товаров и удаление позиций.
- Расчёт итоговой суммы и применение промокода `SALE10` (скидка 10%).
- Сохранение корзины в `localStorage`: данные остаются после перезагрузки страницы.

<img src="./screenshots/CART.png" alt="Корзина с промокодом SALE10" width="600">

*Корзина с применённым промокодом SALE10.*

**Документация и процесс**
- Написала README: описание проекта, запуск, структура, команда и организация работы.
- Работала по командному процессу: задачи в Jira, ветки по шаблону `тип/логин/описание`, изменения через Pull Request.
- Проводила код-ревью Pull Request напарника.

<img src="./screenshots/Jira.png" alt="Доска задач в Jira" width="600">

*Доска задач в Jira.*

<img src="./screenshots/Review.png" alt="Моё ревью Pull Request напарника" width="600">

*Моё ревью Pull Request Katerina.*

## Ссылки

- **Деплой:** [App link](https://evergreen-christmas-store.netlify.app)
- **Репозиторий:** [GitHub Repo link](https://github.com/KateHalitsa/team-store)
- **README:** [README link](https://github.com/KateHalitsa/team-store/blob/main/README.md)
- **Доска задач:** [Jira link](https://katehalitsa.atlassian.net/jira/software/projects/KAN/boards/2?filter=&groupBy=none)
- **Моё интервью:** [Video link](https://youtu.be/wTl8Wx7UsMs)