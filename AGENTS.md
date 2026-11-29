# Агенты в репозитории портфолио

Сайт https://paulos99.github.io/pavel-portfolio/. Код продукта: этот репозиторий, `Paulos99/pavel-portfolio`. Одна статическая страница, сборки нет.

Общие правила команды: репозиторий `Paulos99/grokbot-handover`, файл `AGENTS.md`. В этом проекте те же принципы записаны в `.specify/memory/constitution.md`.

## Перед задачей

1. Прочитать `graphify-out/GRAPH_REPORT.md`.
2. Прочитать `specs/000-current-state/spec.md` и спеку той фичи, которую берёте в работу.
3. Для вопроса по коду смотреть граф: `graphify query`, `graphify path`, `graphify explain` (правило `.cursor/rules/graphify.mdc`).

## Новая работа

Только так, по шагам, каждый шаг смотреть перед следующим:

`/speckit-specify` → `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`

`specs/000-current-state/tasks.md` это реестр долгов, не очередь на implement. Тексты кейсов, бейджи live и контакты без отдельной спеки не менять. Метрики, результаты и контакты не выдумывать. Проект в разработке помечать как in progress.

## После крупных правок кода

Пересобрать граф из корня:

```bash
graphify update .
```

Полная пересборка кода без ключа LLM:

```bash
graphify extract . --code-only
```

Семантика markdown и картинок в этой среде не строилась: нет ключа LLM. Не подставлять ключ в репозиторий. Исключения индекса лежат в `.graphifyignore`.

## Сборка и Pages

Деплой: GitHub Pages, ветка `main`, корень. Своего workflow нет. Файла `.nojekyll` нет, Pages гоняет Jekyll.

`_config.yml` исключает `specs/`, `graphify-out/` и `AGENTS.md`. Без этого исключения Jekyll читает служебный markdown и HTML. Скобки Liquid в них роняют всю сборку, и страница портфолио не публикуется. `.specify/` и `.cursor/` Jekyll пропускает сам: имя начинается с точки.

`.nojekyll` не добавлять ради пряток. С ним Jekyll выключен, `exclude` не действует, служебные папки становятся публичными адресами.

`index.html`, `css/styles.css`, `js/main.js`, `assets/` не менять попутно с правилами и графом.

Секреты не коммитить. В коде только имена переменных. Значения живут в Yandex Cloud Lockbox.

В `main` не сливать без явного «да» Павла.
