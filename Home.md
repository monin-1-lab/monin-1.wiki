# Домашняя

Добро пожаловать в Wiki проекта **monin 1**.

**monin 1** — учебный проект по дисциплине «Программная инженерия». Здесь команда собирает материалы практических работ и сохраняет историю их подготовки.

## Где что находится

| Раздел | Назначение |
| --- | --- |
| [Code](https://github.com/monin-1-lab/monin-1) | Файлы проекта. README знакомит с проектом, а ветка `main` содержит его текущую основную версию. |
| [Commits](https://github.com/monin-1-lab/monin-1/commits/main) | История изменений файлов с автором, датой и пояснением. |
| Wiki | Описание проекта, порядок работы и принятые командой решения. |

## Как внести изменение

1. Откройте нужный файл и проверьте его текущую версию.
2. Подготовьте правку. Например, при добавлении практической работы укажите её номер, цель и путь к результату.
3. Сохраните изменение в Git с сообщением о том, что сделано. Если изменение влияет на работу команды, обновите соответствующую страницу Wiki.

## Первая практическая работа

### Тема 1.1. Организация и репозиторий

Создана [организация monin-1-lab](https://github.com/monin-1-lab) и опубликован репозиторий с описанием и эмблемой проекта. [Первый коммит](https://github.com/monin-1-lab/monin-1/commit/6ac316b28a799d09056a96aaf2812c7431f35388) содержит README и изображение эмблемы.

### Тема 1.2. Документация в Wiki

- [Начало работы](https://github.com/monin-1-lab/monin-1/wiki/Начало-работы) — получение локальной копии проекта.
- [Окружение для разработки системы](https://github.com/monin-1-lab/monin-1/wiki/Окружение-для-разработки-системы) — конфигурация учебного стенда.
- [Документация](https://github.com/monin-1-lab/Docs/wiki) — состав команды и календарь проекта.

## Вторая практическая работа

### Тема 2.0. Подготовка тестовых данных

[Unlimited Parts](https://github.com/monin-1-lab/Unlimited-Parts) — учебный стенд интернет-магазина автозапчастей. В [Issues](https://github.com/monin-1-lab/Unlimited-Parts/issues?q=is%3Aissue) собраны требования, задачи и ошибки из шаблона Microsoft Parts Unlimited. Итерации проекта представлены [шестью спринтами](https://github.com/monin-1-lab/Unlimited-Parts/milestones).

[Тест-план](https://github.com/monin-1-lab/Unlimited-Parts/blob/main/test-plan.md) содержит 71 тест-кейс и 12 наборов. Генератор собран для Windows x64 с помощью [.NET 8 и GitHub Actions](https://github.com/monin-1-lab/Unlimited-Parts/actions/runs/45098574431).

### Тема 2.1. Планирование спринта

Команда PUL-Web планирует раздел «Обучение продуктам». В [эпике](https://github.com/monin-1-lab/Unlimited-Parts/issues/88) объединены функциональность, три пользовательские истории и две задачи. В [плане Sprint 2](https://github.com/monin-1-lab/Unlimited-Parts/blob/main/planning/sprint-2.md) приведены первоначальные и уточнённые оценки. При ёмкости 8 ч две задачи требуют 11 ч.

### Тема 2.2. Канбан и мониторинг

На [канбан-доске PUL-Web](https://github.com/orgs/monin-1-lab/projects/2/views/1) видны обычная и ускоренная дорожки, стадии QA и лимит незавершённой работы. [Панель «Обучение продукту»](https://github.com/monin-1-lab/Unlimited-Parts/blob/main/planning/README.md) показывает Effort, ёмкость и распределение веб-задач по исполнителям. В [истории новых учебников](https://github.com/monin-1-lab/Unlimited-Parts/issues/90) указан внешний Ticket ID `PUG-1234`.

## Третья практическая работа

### Тема 3. Управление календарём и графиками поставок решений

В проекте [«Поставка Веб-приложения»](https://github.com/orgs/monin-1-lab/projects/3/views/1) объединены истории интернет-магазина и команды External integrations. В [календаре команд](https://github.com/monin-1-lab/Unlimited-Parts/blob/main/delivery/README.md) приведены сроки двух внешних итераций и изменения плана. Источник данных для отслеживания посылок запланирован на итерацию 50, а зависящая от него история — на Sprint 4.

## Четвёртая практическая работа

### Тема 4.0. Настройка среды сборки

Для сборки магазина Parts Unlimited выбран временный Windows-агент GitHub Actions с образом `windows-2022`. Каждое задание получает отдельную машину. В [определении конвейера](https://github.com/monin-1-lab/Unlimited-Parts/blob/main/.github/workflows/store-ci.yml) настроены получение исходного кода, восстановление пакетов NuGet и сборка MSBuild в режиме Release с целевой платформой .NET Framework 4.8. Параметры агента и версии инструментов доступны в [журнале сборки](https://github.com/monin-1-lab/Unlimited-Parts/actions/runs/45475943085/job/138736086627) в шаге Inspect Windows runner and restore packages.

### Тема 4.1. Непрерывная интеграция

Конвейер [Parts Unlimited CI-CD](https://github.com/monin-1-lab/Unlimited-Parts/actions/workflows/store-ci.yml) автоматически запускается при изменении приложения или YAML-файла в ветке main, также доступен ручной запуск через Run workflow. Этап Build and test собирает сайт и запускает его модульные тесты. [Первый запуск](https://github.com/monin-1-lab/Unlimited-Parts/actions/runs/45475698129) завершился со статусом Success, все 14 тестов прошли успешно.

Для проверки автоматического запуска изменён заголовок [главной страницы магазина](https://github.com/monin-1-lab/Unlimited-Parts/blob/main/app/src/PartsUnlimitedWebsite/Views/Home/Index.cshtml) с Home Page на Parts Unlimited | Auto Parts Catalog. [Коммит изменения](https://github.com/monin-1-lab/Unlimited-Parts/commit/e21adbb91b34c9db7788ca86b07fe2a75e290966) автоматически вызвал [второй успешный запуск](https://github.com/monin-1-lab/Unlimited-Parts/actions/runs/45475943085), в котором также прошли все 14 тестов.

### Тема 4.2. Конвейер CI/CD как код YAML

В [YAML-файле](https://github.com/monin-1-lab/Unlimited-Parts/blob/main/.github/workflows/store-ci.yml) описаны два связанных задания. После Build and test задание Deploy to temporary IIS Express скачивает собранный артефакт и развёртывает сайт с SQL Server LocalDB на отдельном временном Windows-стенде. Для подключения к базе используется DefaultConnectionString. [Журнал развёртывания](https://github.com/monin-1-lab/Unlimited-Parts/actions/runs/45475943085/job/138736727299) и сводка запуска подтверждают HTTP 200 и обновлённый заголовок витрины.

В [артефактах успешного запуска](https://github.com/monin-1-lab/Unlimited-Parts/actions/runs/45475943085#artifacts) сохранены результаты работы.

- [store-website](https://github.com/monin-1-lab/Unlimited-Parts/actions/runs/45475943085/artifacts/14959710850) — готовые к публикации файлы магазина.
- [test-results](https://github.com/monin-1-lab/Unlimited-Parts/actions/runs/45475943085/artifacts/14960445416) — отчёт TRX с результатами модульных тестов.
- [storefront-response](https://github.com/monin-1-lab/Unlimited-Parts/actions/runs/45475943085/artifacts/14958804051) — HTML главной страницы, полученный после развёртывания.

Учебный стенд работает во время выполнения задания. После проверки IIS Express завершается, а результат проверки сохраняется в сводке и артефактах GitHub Actions.
