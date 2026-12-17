# Лабораторная работа № 6. CSS Grid Layout — Базовый уровень

**Вариант 12.** Страница конференции: программа, спикеры, регистрация.

## Цель работы

Освоить построение двумерных макетов средствами CSS Grid Layout: явная сетка,
`grid-template-areas`, `repeat()`, `minmax()`, `gap`, размещение по линиям и
`span`, а также сочетание Grid с Flexbox внутри компонентов.

## Предметная область

Страница конференции «Цифровая энергетика 2026»: шапка, программа по дням,
спикеры, панель регистрации, подвал.

## Структура проекта

```
lab6-base-conference/
├── css/
│   └── styles.css
├── index.html
└── README.md
```

## Запуск

1. Клонировать репозиторий:
   ```bash
   git clone <URL_РЕПОЗИТОРИЯ>
   cd lab6-base-conference
   ```
2. Открыть `index.html` в браузере (Яндекс Браузер / Google Chrome).

## Реализованные блоки

| № | Блок | Класс | Технология |
|---|------|-------|------------|
| 1 | Шапка | `.conf__header` | Grid-область `header` |
| 2 | Программа | `.conf__program` | Grid-область `program`, внутренняя сетка `.program-grid` |
| 3 | Спикеры | `.conf__speakers` | Grid-область `speakers`, внутренняя сетка `.speakers-grid` |
| 4 | Регистрация | `.conf__registration` | Grid-область `registration`, Flexbox внутри |
| 5 | Подвал | `.conf__footer` | Grid-область `footer` |

## Каркас сетки

```css
.conf {
    display: grid;
    grid-template-columns: var(--sidebar-width) 1fr;
    grid-template-rows: auto 1fr auto auto;
    grid-template-areas:
        "header  header"
        "program speakers"
        "registration registration"
        "footer  footer";
    gap: var(--gap);
}
```

## Применённые свойства Grid

| Свойство | Где применено | Значение |
|----------|---------------|----------|
| `display: grid` | `.conf`, `.program-grid`, `.speakers-grid` | Включение сетки |
| `grid-template-columns` | `.conf` | `var(--sidebar-width) 1fr` |
| `grid-template-rows` | `.conf` | `auto 1fr auto auto` |
| `grid-template-areas` | `.conf` | Карта из 4 строк |
| `repeat()` + `minmax()` | `.program-grid` | `repeat(3, minmax(180px, 1fr))` |
| `repeat()` + `auto-fit` | `.speakers-grid` | `repeat(auto-fit, minmax(130px, 1fr))` |
| `gap` | все сетки | `var(--gap)` = 16px |
| `grid-column: span 2` | `.program-day--keynote` | Пленарный день на 2 колонки |
| `grid-area` | `.conf__header` и др. | Привязка к именованной области |

## Сочетание Grid и Flexbox

- **Grid** — каркас страницы (`.conf`), сетка программы (`.program-grid`),
  сетка спикеров (`.speakers-grid`).
- **Flexbox** — содержимое карточки спикера (`.speaker-card` — колонка
  «имя → роль») и строка панели регистрации (`.registration-bar` —
  «информация → кнопка»).

## Оформление кода

- Отступ — 4 пробела, каждое объявление на отдельной строке.
- Имена классов — kebab-case и БЭМ (`conf__header`, `program-day--keynote`).
- CSS-переменные в `:root` для повторяющихся значений.
- Комментарии-заголовки блоков: `/* ====== Каркас страницы ====== */`.
- Единый порядок свойств: позиционирование → сетка → типографика → цвета.

## Проверка результата

1. Открыть `index.html` — каркас соответствует «карте» областей: шапка и
   подвал на всю ширину, между ними — программа и спикеры.
2. Пленарный день занимает две колонки (эффект `span 2`).
3. При сужении окна карточки спикеров перестраиваются без медиазапросов
   (работает `auto-fit`).
4. F12 → Elements → кнопка **grid** у `.conf` показывает имена областей
   (`header`, `program`, `speakers`, `registration`, `footer`).

## Скриншоты

> Вставить скриншоты страницы и Grid Inspector.

![Страница конференции](docs/screenshot-page.png)

![Grid Inspector: именованные области](docs/screenshot-grid-inspector.png)

## Размещение в репозитории

```bash
git init
git add .
git commit -m "Лабораторная 6 (базовый): HTML-разметка страницы конференции"
git commit -m "Каркас макета на grid-template-areas и CSS-переменных"
git commit -m "Адаптивная сетка спикеров: repeat(auto-fit, minmax())"
git commit -m "Оформлен README с таблицами свойств и скриншотами"
git branch -M main
git remote add origin <URL_ВАШЕГО_РЕПОЗИТОРИЯ>
git push -u origin main
```
