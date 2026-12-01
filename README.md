# Helpdesk CI — версия 1.0.0

**Студент:** Саид Исмаилов

**Группа:** 3Р1

**GitHub:** [bruk4795/helpdesk-ci-ismailov](https://github.com/bruk4795/helpdesk-ci-ismailov)

## Назначение сервиса

Helpdesk CI регистрирует обращения в техническую поддержку. `POST /tickets` сохраняет заявку в PostgreSQL и возвращает срок реакции в поле `response_minutes`. Для `low` срок составляет 480 минут, для `medium` — 240, для `high` — 60, для `critical` — 15. Список заявок доступен через `GET /tickets`, состояние сервиса и подключение к базе можно проверить через `GET /health`.

При недоступности корпоративного Git-сервера служба поддержки создаёт заявку с приоритетом `critical`. Срок реакции — 15 минут.

## Стек

Node.js 22 (не ниже 22.13), npm, PostgreSQL 16, Jest, ESLint, Docker Compose, GitHub Actions и GitHub Container Registry (GHCR).

## Запуск тестов локально

```bash
npm ci
npm run lint
npm test                         # 8 юнит-тестов
docker compose -f compose.test.yaml up -d --wait
DB_NAME=helpdesk_test DB_PORT=55432 npm run test:integration
# 4 интеграционных теста
docker compose -f compose.test.yaml down
```

Интеграционные тесты используют отдельную настоящую PostgreSQL-базу `helpdesk_test`. Внутри GitHub Actions Postgres доступен по `localhost:5432`; локально — `localhost:55432`. Приложение внутри Compose обращается к БД по имени сервиса `db`, порт 5432.

## Локальный запуск приложения

```bash
docker compose up -d --build --wait
curl -f http://localhost:3000/health
curl -f -H 'Content-Type: application/json' -d '{"title":"VPN does not connect","priority":"critical"}' http://localhost:3000/tickets
curl -f http://localhost:3000/tickets
docker compose ps
docker compose down
```

API доступен на порту 3000. Именованный том `helpdesk_data` сохраняет обращения после остановки контейнеров.

## Проверка готового выпуска из GHCR

Для запуска версии 1.0.0 используйте тег образа с полным SHA коммита публикации.

```bash
export APP_IMAGE='ghcr.io/bruk4795/helpdesk-ci-ismailov:2a58117771d8887ac58c8763a3873eaa2772431c'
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

## История Git-flow и доказательства

| Доказательство | Ссылка или значение |
|---|---|
| Первый PR `feature/pipeline → develop` (зелёный) | [PR №1](https://github.com/bruk4795/helpdesk-ci-ismailov/pull/1) |
| Правила защиты `main` и `develop` | Слияние через PR с актуальной веткой и успешными `lint` и `test`. Правила действуют и для администраторов. |
| PR `feature/critical-priority → develop` | [PR №2](https://github.com/bruk4795/helpdesk-ci-ismailov/pull/2) |
| Красный Actions для коммита `05c26de` | [Запуск 46648536102](https://github.com/bruk4795/helpdesk-ci-ismailov/actions/runs/46648536102). `lint` прошёл, 7 юнит-тестов прошли, тест на `critical` упал с `RangeError: Unknown priority`. GitHub заблокировал слияние в `develop`. |
| Зелёный Actions после исправления `1c7180d` | [Запуск 46673596235](https://github.com/bruk4795/helpdesk-ci-ismailov/actions/runs/46673596235). ESLint, 8 юнит-тестов и 4 интеграционных теста прошли. |
| PR `release/1.0.0 → main` | [PR №3](https://github.com/bruk4795/helpdesk-ci-ismailov/pull/3) объединён после успешных обязательных проверок. |
| PR `release/1.0.0 → develop` | [PR №4](https://github.com/bruk4795/helpdesk-ci-ismailov/pull/4) |
| Успешный Actions `push main` (lint → test → build-and-push) | [Запуск 46677030265](https://github.com/bruk4795/helpdesk-ci-ismailov/actions/runs/46677030265) |
| Опубликованный Docker-образ | [Пакет GHCR](https://github.com/bruk4795/helpdesk-ci-ismailov/pkgs/container/helpdesk-ci-ismailov). Реестр вернул для тегов `latest` и полного SHA один digest — `sha256:92f47ad7dc3b9e6fda051e9b9933f3ca8247b3fdd839456ade673de557c872d2`. |
| Полный SHA коммита публикации в `main` | `2a58117771d8887ac58c8763a3873eaa2772431c` |
| Git-тег релиза | [v1.0.0](https://github.com/bruk4795/helpdesk-ci-ismailov/tree/v1.0.0) |

**Этапы сдачи:** 6 наборов скриншотов или краткий отчёт с изображениями: (1) локальные тесты и стенд, (2) первый PR + защита, (3) красный PR, (4) зелёный повтор, (5) выпуск + GHCR, (6) скачанный SHA-образ и его проверка.
