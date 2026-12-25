Конечно. Вот **целый README одним куском**, со ссылками на твои скриншоты `1.png` … `12.png` и `13.webp`. Просто скопируй всё целиком и вставь в `README.md`.

```markdown
# Лабораторная работа №3. CI/CD

## 1. Цель работы

Освоить CI/CD: построить пайплайны, которые проверяют, собирают, сканируют, публикуют и деплоят приложение, не пропускают плохой код и позволяют быстро откатить неудачный релиз.

## 2. Приложение и структура проекта

Используется сервис заметок из лабораторных №0 и №2: frontend (HTML + Nginx), backend (Python, Flask) и база данных PostgreSQL.

```text
├── .github/workflows/   ci-bad.yml, ci-good.yml
├── backend/             app.py, requirements.txt, Dockerfile.bad, Dockerfile.good
├── frontend/            index.html, Dockerfile
├── nginx/               default.conf
├── screenshots/
└── docker-compose.yml
```

## 3. Плохой пайплайн (ci-bad.yml)

1. **Секреты записаны в YAML** (`DB_PASSWORD`, `DOCKER_HUB_TOKEN`, значения демонстрационные). Их видит любой, у кого есть доступ к репозиторию.
2. **Версии экшенов не зафиксированы** (`@v4`, `@v5`, `@master`). Код под тегом или веткой может измениться.
3. **Нет кеширования зависимостей.** Они скачиваются при каждом запуске.
4. **Тест не блокирует пайплайн** из-за `continue-on-error: true`.
5. **Trivy не блокирует пайплайн** из-за `exit-code: '0'`.

```yaml
name: CI Bad (демонстрация плохих практик)

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  bad-pipeline:
    runs-on: ubuntu-latest
    env:
      # BAD PRACTICE #1: секреты захардкожены прямо в YAML
      DB_PASSWORD: supersecret123
      DOCKER_HUB_TOKEN: dckr_pat_1234567890abcdef

    steps:
      # BAD PRACTICE #2: версия экшена не зафиксирована по SHA
      - uses: actions/checkout@v4

      # Используем Python 3.11, чтобы psycopg2-binary собрался
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      # BAD PRACTICE #3: нет кеширования зависимостей
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r backend/requirements.txt

      # BAD PRACTICE #4: тест не блокирует деплой (continue-on-error)
      - name: Run tests (намеренно не блокирует)
        continue-on-error: true
        run: |
          python -c "assert 1 == 2, 'Этот тест всегда падает'"

      - name: Build image
        run: docker build -f backend/Dockerfile.good -t lab3-backend:bad-pipeline .

      # BAD PRACTICE #5: Trivy не падает на CRITICAL (exit-code: 0)
      - name: Trivy scan (без блокировки)
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: lab3-backend:bad-pipeline
          severity: CRITICAL
          exit-code: '0'

      - name: Deploy (просто для вида)
        run: echo "Деплой прошёл, хотя тесты падали и скан не блокировал"
```

Пайплайн зелёный, хотя тест падает, а Trivy находит 9 CRITICAL.

![CI Bad](screenshots/1.png)
*Рисунок 1 — Зелёный прогон плохого пайплайна*

![Тест](screenshots/2.png)
*Рисунок 2 — Тест упал, но пайплайн продолжился*

![Trivy](screenshots/3.png)
*Рисунок 3 — Шаг Trivy не останавливает пайплайн*

![Таблица Trivy](screenshots/4.png)
*Рисунок 4 — Total: 9 (CRITICAL: 9)*

## 4. Хороший пайплайн (ci-good.yml)

Стадии: `test` (lint и проверка) → `build` (сборка, Trivy, push) → `deploy` (`docker compose up`, `curl`).

- Доступ к Docker Hub берётся из GitHub Secrets.
- Экшены зафиксированы по SHA коммита.
- Кешируются зависимости pip и слои Docker (`type=gha`).
- `needs` не даёт запустить следующую стадию после ошибки.
- Trivy падает на CRITICAL, для которых есть исправление.

```yaml
name: CI Good

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11 # v4.1.1
      - uses: actions/setup-python@0a5c61591373683505ea898e09a3ea4f39ef2b9c # v5.0.0
        with:
          python-version: '3.11'
          cache: 'pip'
          cache-dependency-path: backend/requirements.txt
      - name: Install dependencies
        run: |
          pip install -r backend/requirements.txt
          pip install flake8
      - name: Lint
        run: flake8 backend/app.py --select=E9,F63,F7,F82
      - name: Test
        run: python -c "assert 1 == 1"

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11
      - uses: docker/setup-buildx-action@f95db51fddba0c2d1ec667646a06c2ce06100226 # v3
      - name: Build backend image
        uses: docker/build-push-action@4a13e500e55cf31b7a5d59a38ab2040ab0f42f56 # v5
        with:
          context: .
          file: backend/Dockerfile.good
          load: true
          tags: orlovavn/lab3-backend:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Trivy gate (fail on CRITICAL)
        uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0
        with:
          image-ref: orlovavn/lab3-backend:${{ github.sha }}
          format: table
          severity: CRITICAL
          ignore-unfixed: true
          exit-code: '1'

      - name: Login to DockerHub
        uses: docker/login-action@343f7c4344506bcbf9b4de18042ae17996df046d # v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Push
        uses: docker/build-push-action@4a13e500e55cf31b7a5d59a38ab2040ab0f42f56
        with:
          context: .
          file: backend/Dockerfile.good
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/lab3-backend:${{ github.sha }}
            ${{ secrets.DOCKERHUB_USERNAME }}/lab3-backend:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11
      - name: Deploy with docker compose
        run: |
          docker compose up -d
      - name: Smoke test
        run: |
          sleep 20
          curl -f http://localhost:8080/api/notes
```

![CI Good](screenshots/5.png)
*Рисунок 5 — Зелёный прогон хорошего пайплайна*

Шаг Test пока является заглушкой (`assert 1 == 1`) и не проверяет логику приложения. Пароль PostgreSQL в `docker-compose.yml` остался открытым учебным значением.

## 5. Пайплайн ловит плохой код

В коммите `ddd86af` проверка заменена на `assert 1 == 2`. Job `test` упал, `build` и `deploy` не запускались.

![Красный прогон](screenshots/6.png)
*Рисунок 6 — test красный, build и deploy пропущены*

![Лог теста](screenshots/7.png)
*Рисунок 7 — AssertionError в шаге Test*

Коммит `6c29cb1` вернул рабочую проверку.

## 6. Security gate: Trivy до и после

### 6.1. Что происходило в пайплайне

Первый запуск хорошего пайплайна собирал `slim` без обновления пакетов и остановился на Trivy gate: 9 CRITICAL.

![Trivy gate](screenshots/8.png)
*Рисунок 8 — Gate остановил пайплайн*

Что чинили: добавили `apt-get update && apt-get upgrade -y` в `Dockerfile.good` и `ignore-unfixed: true` в Trivy gate. Обновились `libgnutls30`, `libssl3`, `openssl` и `perl-base`, после этого gate прошёл.

![Trivy после](screenshots/9.png)
*Рисунок 9 — Gate после исправления*

### 6.2. Что закрыть не удалось

- 2 CRITICAL: `libsqlite3-0` (CVE-2025-7458) и `zlib1g` (CVE-2023-45853). Исправленных пакетов в Debian 12 на момент сканирования нет.
- 87 HIGH в системных пакетах: исправленных версий тоже нет.
- 3 HIGH в Python-пакетах `setuptools` и `wheel`: исправления есть, но эти пакеты в образе не обновлялись. Gate настроен только на CRITICAL, поэтому они его не блокируют.

Из-за `ignore-unfixed: true` gate показывает 0 CRITICAL, хотя две неисправимые уязвимости в образе остаются.

## 7. Хороший код доезжает сам

Все стадии прошли: образ собран, просканирован, отправлен в Docker Hub и поднят на раннере GitHub. `curl` вернул `[]`: API отвечает, заметок пока нет.

![CI Good после исправления теста](screenshots/10.png)
*Рисунок 10 — Зелёный прогон после исправления теста*

![Smoke test](screenshots/11.png)
*Рисунок 11 — Проверка живого сервиса*

## 8. Откат (rollback)

### 8.1. Версионирование

Образы получают теги `latest` и полный SHA коммита. `docker-compose.yml` берёт образ из переменной `BACKEND_IMAGE`, поэтому для отката пересборка не нужна.

Откат выполнялся на своём Mac (Apple Silicon). Образ собран только под amd64, поэтому перед запуском нужно `export DOCKER_DEFAULT_PLATFORM=linux/amd64`.

![Контейнеры](screenshots/12.png)
*Рисунок 12 — Рабочая версия на локальной машине: контейнеры healthy*

### 8.2. Сломали

Коммит `b45c23b`: `/health` отвечает `500`. Образ опубликован, деплой этой версии:

```bash
docker compose pull backend
docker compose up -d
```

`backend` стал unhealthy, `frontend` не запустился.

### 8.3. Откатили

```bash
time BACKEND_IMAGE=orlovavn/lab3-backend:58491a5dda1d426a89b0a2cd3031b3021f004a1b docker compose up -d
curl -f http://localhost:8080/api/notes
```

Команда отката заняла **7,739 секунды**.

![Rollback](screenshots/13.webp)
*Рисунок 13 — Сломали → откатили → сервис снова живой*

После демонстрации `/health` исправлен коммитом `5571145`.

## 9. Вывод

Плохой пайплайн пропустил падающий тест и уязвимости. Хороший остановил и то, и другое, а исправленный код довёл до запущенного сервиса. Благодаря тегам по SHA неудачный релиз откатывается одной командой без пересборки.
```
