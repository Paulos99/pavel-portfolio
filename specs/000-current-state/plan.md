# План: зафиксировать текущее состояние, не меняя сайт

**Branch**: `000-current-state` | **Date**: 2026-11-29 | **Spec**: [spec.md](spec.md)

**Input**: ретроспектива `Paulos99/pavel-portfolio`. План описывает, как устроен репозиторий и что добавлено вокруг кода. Реализации продукта в этом плане нет.

## Summary

Сайт уже собран руками и публикуется GitHub Pages из корня `main`. Эта ветка добавляет Spec Kit (`.specify/`, скиллы `.cursor/skills/speckit-*`), конституцию, ретро-спеку и граф Graphify (`graphify-out/`). `index.html`, `css/styles.css`, `js/main.js`, `assets/` и `README.md` не переписывались. `specify init --here --force --integration cursor-agent` прогнан на чистом дереве (флаг `--non-interactive`, чтобы команда не ждала выбора в терминале). `git diff` по уже отслеживаемым файлам после init был пуст.

## Technical Context

**Language/Version**: HTML, CSS, один файл JavaScript без сборщика и без модулей. Python на сайте не используется.

**Primary Dependencies**: шрифты Google Fonts (Manrope, Bebas Neue) в `index.html`. npm-зависимостей нет.

**Storage**: нет. Заявка остаётся в буфере обмена браузера. Картинка портрета в `assets/pavel.jpg`.

**Testing**: автоматических тестов нет. Проверка этой ветки: `git diff` по файлам сайта пуст, служебные пути вычеркнуты из Jekyll.

**Target Platform**: GitHub Pages, project site, ветка `main`, каталог `/`.

**Project Type**: статический one-pager.

**Performance Goals**: числовых SLO в коде нет. Превью грузятся лениво. Анимации снимаются при `prefers-reduced-motion`.

**Constraints**: не менять тексты, вёрстку и скрипт в инфраструктурной ветке. Не коммитить секреты. Не отдавать служебные папки через Pages. Не выдумывать метрики и контакты.

**Scale/Scope**: один URL, пять кейсов, одна форма, три режима превью.

## Constitution Check

- I. Код остаётся в GitHub. Ветка открывает pull request, в `main` не сливается без «да».
- II. Секретов в новых файлах нет. Новых переменных окружения нет.
- III. Сборки не появилось. Деплой по-прежнему корень `main`. Jekyll не читает новые служебные пути.
- IV. Кейсы в спеке пересказаны из `index.html`. Новых цифр и контактов нет.
- V. Палитра и брейкпоинты в этой ветке не менялись.

## Структура репозитория

```text
index.html          страница
css/styles.css      стили, анимации, брейкпоинты
js/main.js          меню, появление, наклон, форма, превью
assets/pavel.jpg    портрет
assets/previews/    три jpg, в разметке не используются
README.md           короткое описание и ссылки
_config.yml         exclude для Jekyll, чтобы Pages не споткнулся
.specify/           Spec Kit 1.4.5: конституция, шаблоны, скрипты
.cursor/skills/     скиллы speckit-* и graphify
.cursor/rules/      graphify.mdc от graphify install --platform cursor
specs/000-current-state/   эта ретро-спека, план, реестр долгов
graphify-out/       граф кода (AST, без семантики документов)
```

## Как уходит деплой

1. У репозитория включены GitHub Pages (`has_pages: true`). Своего workflow нет, источник: ветка `main`, корень.
2. Pages запускает Jekyll, потому что `.nojekyll` нет. Проверка живого сайта: `https://paulos99.github.io/pavel-portfolio/.nojekyll` отдаёт 404.
3. Jekyll не копирует каталоги, имя которых начинается с точки или с `_` (кроме собственных служебных). Поэтому `.specify/` и `.cursor/` на сайт не попадают.
4. `specs/`, `graphify-out/` и `AGENTS.md` точкой не защищены. В графе и в спеках встречаются скобки Liquid. Такая страница роняет всю сборку Pages, не только себя. `_config.yml` исключает эти пути:

```yaml
exclude:
  - specs
  - graphify-out
  - AGENTS.md
```

5. `_config.yml` не задаёт theme, title и markdown. Набор публикуемых файлов сайта остаётся прежним: `index.html`, `css/`, `js/`, `assets/`, `README.md`.
6. Файл `.nojekyll` специально не добавлен. С ним Jekyll выключается, `exclude` перестаёт работать, и `specs/` вместе с `graphify-out/` становятся публичными URL рядом с портфолио.

Слияние этого запроса в `main` само по себе включит деплой: Pages публикует `main`. Поэтому запрос не сливать без явного «да».

## Граф

Команда сборки: `GRAPHIFY_BACKEND=none graphify extract . --code-only`. Так Graphify индексирует код локальным AST и не ходит в LLM. Сам `extract` пишет `graph.json` и не пишет `GRAPH_REPORT.md`. Отчёт и `graph.html` добирает `graphify cluster-only . --no-label`: ключа на имена сообществ нет, подписи остаются `Community N`.

`.graphifyignore` отсекает `.specify/`, `.cursor/`, `specs/`, `graphify-out/`, `_config.yml` и картинки, чтобы скрипты Spec Kit и ключ `exclude` не становились узлами сайта.

Что попало в граф на 29.11.2026:

- Узлов 3, рёбер 2, сообщество одно. Оба ребра внутри `js/main.js`: файл содержит `copyText()` (строка 67) и `fitPreview()` (строка 127).
- `index.html`, `README.md` и `AGENTS.md` команда `--code-only` считает документами и пропускает. Разметка страницы в граф не входит, пока нет семантического прохода.
- `css/styles.css` прочитан как код, AST пустой: символов из стилей не вышло.
- Циклов импорта нет. Неожиданных связей нет. Сообщество меньше трёх узлов, отчёт его не раскрывает.

Повтор после крупных правок кода: `graphify update .` (AST, без ключа) или снова `graphify extract . --code-only`, затем `graphify cluster-only . --no-label`, если нужен свежий `GRAPH_REPORT.md`.

Кэш `graphify-out/cache/` и маркер `.graphify_root` (в нём абсолютный путь машины) в git не входят (`.gitignore`).

## Что сознательно не делалось

- Не запускался `/speckit-implement` по долгам из `tasks.md`.
- Не ставился git-hook Graphify.
- Не менялись тексты кейсов, форма, стили и скрипт.
- Не добавлялся `.nojekyll`.
- Не выдумывались метрики, результаты и контакты.

## Долги

Открытый список с файлами: [tasks.md](tasks.md). Это реестр, не очередь реализации. Пункты без новой спеки не выполнять.
