# Helpdesk CI — КТ 3 DevOps

**Студент:** [ВПИСАТЬ ФИО]  
**Группа:** [ВПИСАТЬ ГРУППУ]  
**GitHub:** [ВПИСАТЬ HTTPS-ССЫЛКУ НА РЕПОЗИТОРИЙ]

## Назначение сервиса

Helpdesk CI — небольшой IT-сервис регистрации обращений в техническую поддержку (например, недоступен корпоративный Git-сервер). POST `/tickets` записывает заявку в PostgreSQL и рассчитывает время реакции по приоритету: `low` — 480 мин, `medium` — 240 мин, `high` — 60 мин. В отдельной feature-ветке добавляется `critical` — **15 минут**.

## Стек

Node.js 22 (не ниже 22.13), npm, PostgreSQL 16, Jest, ESLint, Docker Compose, GitHub Actions и GitHub Container Registry (GHCR).

## Запуск тестов локально

```bash
npm ci
npm run lint
npm test                         # до critical: 7 unit, после: 8 unit
docker compose -f compose.test.yaml up -d --wait
DB_NAME=helpdesk_test DB_PORT=55432 npm run test:integration
# до critical: 3 integration, после: 4 integration
docker compose -f compose.test.yaml down
```

Интеграционные тесты используют отдельную настоящую PostgreSQL-базу `helpdesk_test`. Внутри GitHub Actions Postgres доступен по `localhost:5432`; локально — `localhost:55432`. Приложение внутри Compose обращается к БД по имени сервиса `db`, порт 5432.

## Локальный запуск приложения

```bash
docker compose up -d --build --wait
curl -f http://localhost:3000/health
curl -f -H 'Content-Type: application/json' -d '{"title":"VPN does not connect","priority":"high"}' http://localhost:3000/tickets
curl -f http://localhost:3000/tickets
docker compose ps
docker compose down
```

Порт API — `3000`; именованный том `helpdesk_data` сохраняет обращения. `docker compose down -v` не используем без необходимости. Пароль `local_training_only` предназначен исключительно для учебного окружения, не для production.

## Проверка готового выпуска из GHCR

Выполнить **после** реальной публикации из `main` (заменить логин, репозиторий и полный SHA):

```bash
export APP_IMAGE='ghcr.io/ЛОГИН/НАЗВАНИЕ-РЕПО:ПОЛНЫЙ_SHA'
docker compose pull app
docker compose up -d --no-build --wait
docker compose images
curl -f http://localhost:3000/health
curl -f -H 'Content-Type: application/json' -d '{"title":"Git server unavailable","priority":"critical"}' http://localhost:3000/tickets
curl -f http://localhost:3000/tickets
docker compose down
```

Проверить `response_minutes: 15`, имя GHCR-образа и полный SHA в `docker compose images`.

## Как устроен CI/CD

Workflow `.github/workflows/ci-cd.yml` запускается по `push`/`pull_request` для `main` и `develop`. `lint` проверяет ESLint; `test` через `needs: lint` запускает Jest unit и integration на настоящем PostgreSQL. `build-and-push` имеет `needs: test` и выполняется **только** при `push` в `main`: образ в `ghcr.io` получает теги полного `${{ github.sha }}` и `latest`. В PR и `develop` публикация пропущена.

- **CI** — автоматические lint + тесты при изменении кода.
- **Continuous Delivery** — публикация проверенного Docker-образа в GHCR.
- **Deployment** — фактический запуск опубликованного образа; в задании он делается **вручную** через Compose.
- **Почему SHA?** Полный SHA однозначно связывает работающий образ с конкретным коммитом.
- **Почему красный PR нельзя слить?** Не только из-за ошибки теста: реально настроена защита целевой ветки, требующая зелёные статусы `lint` и `test`.

## История Git-flow и доказательства (ЗАПОЛНИТЬ ПО ФАКТУ)

| Доказательство | Ссылка или значение |
|---|---|
| Первый PR `feature/pipeline → develop` (зелёный) | [ссылка] |
| Правила защиты `main` и `develop` | [скриншот / пояснение] |
| PR `feature/critical-priority → develop` | [ссылка] |
| Красный Actions `test`: Unknown priority, merge blocked | [ссылка на run] |
| Зелёный Actions после фикса: 8 unit + 4 integration | [ссылка на run] |
| PR `release/1.0.0 → main` | [ссылка] |
| PR `release/1.0.0 → develop` | [ссылка] |
| Успешный Actions `push main` (lint → test → build-and-push) | [ссылка] |
| Пакет `ghcr.io` / Packages | [ссылка] |
| Полный SHA выпуска (`git rev-parse HEAD`) | [40 символов] |
| Git-тег релиза | `v1.0.0` |

**Этапы сдачи:** 6 наборов скриншотов или краткий отчёт с изображениями: (1) локальные тесты и стенд, (2) первый PR + защита, (3) красный PR, (4) зелёный повтор, (5) выпуск + GHCR, (6) скачанный SHA-образ и его проверка.

> Пожалуйста, не подставляйте вымышленные ссылки: эту таблицу необходимо заполнить после фактического выполнения действий на GitHub.
