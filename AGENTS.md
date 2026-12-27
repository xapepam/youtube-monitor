# AGENTS.md — контекст и правила для ИИ-агентов

Читается агентом первым. Здесь — назначение, архитектура, грабли YouTube и
правила сборки/обновления. Пользовательская документация — `README.md`.

## 1. Что это

`youtube-monitor` — лёгкий C++ сервис (C++17, libcurl + nlohmann-json), который
периодически измеряет скорость загрузки YouTube: получает прямую ссылку на
видео через внутренний player API YouTube, скачивает до 5 МБ и отдаёт
скорость в `GET /status` (JSON). Работает в контейнере на MikroTik RouterOS
(RB5009UG+S+, arm64) и используется в связке с `../vless-monitor`:
`router/autoswitch.rsc` в `vless-monitor` читает `http://172.22.155.246:8000/status`
и при свежем `status=ok` и `speed_mbps < 6` переключает VLESS-ноду.

**Не требует** Python, yt-dlp и Node.js в рантайме: в контейнере только
бинарник + `libcurl`/`libstdc++`/`ca-certificates`.

## 2. Карта файлов

| Файл | Роль |
|---|---|
| `youtube-monitor.cpp` | Получение Visitor ID, запрос player API, выбор формата ≤1080p, замер скорости, `RetryableError`. |
| `visionos-client.inc` | Захешированный (байты) JSON-конфиг клиента `VISIONOS` (clientName 101, v1.02) для `/youtubei/v1/player`. |
| `monitor-service.inc` | Рабочий поток, ретраи/резервные видео, env-настройки, HTTP `/status`. |
| `Dockerfile` | Многоэтапная сборка Alpine (build: g++/curl-dev/nlohmann-json; runtime: ca-certificates/libcurl/libstdc++). |
| `README.md` | Пользовательский контракт: env, API, сборка, установка на RouterOS. |

## 3. Как работает выдача ссылки (важно)

1. `get_visitor(video_id)` — GET `https://www.youtube.com/watch?v=<id>` (UA Chrome,
   `Accept-Language: en-US`), из HTML вырезается `"visitorData": "..."`.
2. `get_video_url(config, visitor, video_id)` — POST на
   `https://www.youtube.com/youtubei/v1/player?prettyPrint=false` с конфигом
   `VISIONOS`, заголовком `X-Goog-Visitor-Id` и `videoId` в теле.
3. Проверяется `playabilityStatus.status == "OK"`, затем среди `adaptiveFormats`
   и `formats` ищется `video/*` высотой ≤1080p с прямой `url` `https://`.
   Берётся максимальная высота, при равенстве — максимальный `bitrate`.
4. `measure_speed(url, timeout)` — GET с `Range: 0-4999999` (5 МБ), скорость
   по `CURLINFO_TOTAL_TIME`, лимит достигается через `CURLOPT_WRITEFUNCTION`.

`visionos` выбран потому, что не требует JS-плеера/расшифровки `n`-sig: у
него в `adaptiveFormats` уже прямые `url` (с `sig`, но без `n`). Проверено:
скачивание `Range` с такого URL отдаёт `206` и нормальную скорость.

## 4. Главная грабля: бот-проверка YouTube (`LOGIN_REQUIRED`)

**Инцидент 2026-12-27.** На роутере `youtube-monitor` (0.1.2) перестал
тестировать: `status=error`, `detail="Видео: LOGIN_REQUIRED, Sign in to
confirm you're not a bot"`, `error_count=3` (видео `jmRI3Ew4BvA`).

Что выяснено (локальные проверки + yt-dlp issues #18294/#18300/#18331):

- YouTube с декабря 2026 массово включает A/B бот-проверку для анонимных
  запросов к player API. `LOGIN_REQUIRED` приходит на **уровне ответа API**
  (HTTP 200, `playabilityStatus`), до форматов/PO-токенов.
- Это вероятностно и зависит от IP/клиента/видео/времени: одно и то же
  видео отдаёт то `OK`, то `LOGIN_REQUIRED`; самые популярные/«доверенные»
  видео (например, `dQw4w9WgXcQ`) обычно проходят, а `jmRI3Ew4BvA`,
  `jNQXAC9IVRw`, `Mqz...` — часто нет. Повтор запроса с новым Visitor ID
  иногда срабатывает (наблюдали успех на 8-й попытке).
- `yt-dlp`/`yt-downloader` (GUI 4.3.0 на этой машине) используют
  yt-dlp nightly + node JS runtime (`--no-js-runtimes --js-runtime node:...`)
  для JS-challenge `n`-sig и клиенты `tv_samsung`+`visionos`, но **это не
  лечит бот-проверку**: yt-dlp тоже получает `LOGIN_REQUIRED` на тех же
  видео. Переписывать монитор на yt-dlp+node из-за этого не нужно и тяжело
  для роутера.

**Что сделано в 0.1.3 (не удалять):**

- `RetryableError` для быстрых ответов: `playabilityStatus != OK`,
  «Visitor ID не найден», «Прямая ссылка на видео не найдена».
- В `worker` цикл попыток до `YTM_FETCH_ATTEMPTS` (по умолчанию 10, 1–50):
  на каждой попытке заново берётся свежий Visitor ID, видео чередуются
  (основные из `YTM_VIDEO_URL` + резервные), между попытками пауза 250 мс,
  общий лимит попыток 30 с. Сетевые ошибки/таймауты не ретраятся (чтобы не
  зависать при упавшем туннеле).
- Несколько видео в `YTM_VIDEO_URL` (через запятую/пробел/`;`) и
  `YTM_FALLBACK_VIDEOS` (если env не задан — встроенный список:
  `dQw4w9WgXcQ`, `jNQXAC9IVRw`, `aqz-KE-bpKQ`; пустое значение отключает).
- **Запоминается последнее рабочее видео** (`preferred`): следующая проверка
  начинается с него; исходное видео пробуется снова, только если оно
  перестало работать.
- В `/status` добавлено поле `video_id` (основное или резервное, с которого
  реально качали; при ошибке `null`). `detail` при исчерпании попыток:
  `"Не удалось получить ссылку (попыток: N): ..."`.

**Не делать:** не убирать ретраи/резерв; не возвращать один жёстко заданный
`YTM_VIDEO_URL` как единственный; не пытаться «лечить» бот-проверку
PO-токенами (она до них). Если меняется формат ответа YouTube — проверить
`visionos` через `curl`/Python и при необходимости обновить байты
`visionos-client.inc`.

## 5. Контракт `/status`

```json
{
  "status": "starting|ok|error",
  "speed_mbps": 42.2,
  "video_id": "dQw4w9WgXcQ",
  "low_count": 0,
  "error_count": 0,
  "checked_at": "2026-12-27T15:31:38Z",
  "detail": "Загружено 5000000 байт за 1.23 с"
}
```

- `low_count` растёт при успешной скорости ниже `YTM_LOW_MBPS`, иначе 0.
- `error_count` растёт при любой ошибке цикла, при успехе 0.
- `speed_mbps` при ошибке `null` (последняя скорость не сохраняется).
- Формат JSON совместим с `vless-monitor/router/autoswitch.rsc`: он читает
  `status`, `speed_mbps`, `checked_at`; новые поля игнорируются.
- Менять формат JSON — синхронно обновлять README и §4.23 в
  `../vless-monitor/AGENTS.md`.

## 6. Сборка и проверка

Локально:

```bash
cd /data/Storage_1TB/Git/youtube-monitor
g++ -std=c++17 -O2 -Wall -Wextra -pthread \
  youtube-monitor.cpp -o /tmp/youtube-monitor-cpp \
  $(pkg-config --cflags --libs libcurl)

YTM_VIDEO_URL="https://www.youtube.com/watch?v=jmRI3Ew4BvA" \
YTM_INTERVAL=5 YTM_TIMEOUT_SECONDS=20 /tmp/youtube-monitor-cpp &
# подождать 5-10 с (первый цикл может занять пару попыток)
curl -sS http://127.0.0.1:8000/status | python3 -m json.tool
# ожидаемо: status=ok, video_id (может быть резервным), speed_mbps > 0
# убить процесс: pkill -f /tmp/youtube-monitor-cpp
```

Проверка fallback/ошибок:

```bash
# UNPLAYABLE на первом видео → должен перейти на dQw4w9WgXcQ:
YTM_VIDEO_URL="fJ9rUzIMcZQ" YTM_INTERVAL=3 /tmp/youtube-monitor-cpp
# все видео недоступны → status=error, video_id=null, detail с "(попыток: N)":
YTM_VIDEO_URL="fJ9rUzIMcZQ BaW_jenozKc" YTM_FALLBACK_VIDEOS="" \
  YTM_FETCH_ATTEMPTS=2 YTM_INTERVAL=5 /tmp/youtube-monitor-cpp
# невалидный env:
YTM_VIDEO_URL="dQw4w9WgXcQ" YTM_FETCH_ATTEMPTS=0 /tmp/youtube-monitor-cpp
```

Контейнер `amd64` (rootless podman работает):

```bash
podman build --platform linux/amd64 -t youtube-monitor:0.1.3-amd64 .
podman run -d --rm --name youtube-monitor-test -p 127.0.0.1:18000:8000 \
  -e YTM_VIDEO_URL="dQw4w9WgXcQ" -e YTM_INTERVAL=5 \
  localhost/youtube-monitor:0.1.3-amd64
sleep 10; curl -sS http://127.0.0.1:18000/status | python3 -m json.tool
podman stop youtube-monitor-test
```

Архив `arm64` для роутера:

> **Сборка arm64 (проверено 2026-12-27).** Rootless-сборка `arm64` на этой машине прошла
> успешно (бинарник исполняется под qemu; образ `linux/arm64`), при условии
> что в binfmt зарегистрирован `qemu-aarch64` с флагом `F`
> (`/usr/bin/qemu-aarch64-static`). Если упадёт `Exec format error` —
> повторить через `sudo podman ...` (rootful); пароль sudo агент ввести не
> может, команду выполняет пользователь.

```bash
podman build --platform linux/arm64 \
  -t youtube-monitor:0.1.3-arm64 .
podman image inspect localhost/youtube-monitor:0.1.3-arm64 \
  --format '{{.Os}}/{{.Architecture}}'   # linux/arm64
podman save --format docker-archive \
  -o youtube-monitor-0.1.3-arm64.tar \
  localhost/youtube-monitor:0.1.3-arm64
```

Готовый архив 0.1.3: `youtube-monitor-0.1.3-arm64.tar` (18M, sha256
`1de954e0cd47bc9312e2be6a8005686dce5b3442a17d4a7256e0820de2e0be78`).

`*.tar` в `.gitignore` — архив это локальный артефакт для загрузки на роутер,
в git он не коммитится (как и предыдущие `0.1.1`/`0.1.2`).

## 7. Развёртывание на роутере (обновление)

Текущий адрес API: `http://172.22.155.246:8000/status` (veth-youtube
`172.22.155.244/30`, env-list `youtube-monitor`). На 2026-12-27 развёрнут
`youtube-monitor-0.1.3-arm64` (name/tag/root-dir версионированные,
`image-id=2d0a4aa56875d850481b7989ccaf3a9318587b037a82ea7e7dc0c8b0b8b009ac`).

**Проверенная процедура обновления (нельзя просто `set file=`):**

```routeros
/file/print where name~"youtube-monitor"   # точное имя файла!
/container/print detail where interface=veth-youtube
/container/stop [find name="youtube-monitor-0.1.2-arm64"]
# дождаться флага S (остановка асинхронная), затем:
/container/remove [find name="youtube-monitor-0.1.2-arm64"]
```

```routeros
/container/add \
    file=Storage_4Gb/youtube-monitor/youtube-monitor-0.1.3-arm64.tar \
    interface=veth-youtube \
    envlists=youtube-monitor \
    root-dir=/Storage_4Gb/youtube-monitor/youtube-monitor-0.1.3 \
    dns=95.167.167.95,95.167.167.96,77.88.8.8,77.88.8.1 \
    hostname=youtube-monitor \
    name=youtube-monitor-0.1.3-arm64 \
    memory-high=96MiB memory-max=128MiB \
    logging=yes start-on-boot=yes

# дождаться распаковки (tag/image-id/default-cmd заполнятся), затем:
/container/start [find name="youtube-monitor-0.1.3-arm64"]
/container/print detail where name~"youtube-monitor"
```

Грабли обновления (наступили 2026-12-27):

- tar на этом роутере лежит в `Storage_4Gb/youtube-monitor/`, а не в корне
  `Storage_4Gb`; `file=` должен точно совпадать с путём из `/file/print`
  (`Storage_4Gb/youtube-monitor/youtube-monitor-0.1.3-arm64.tar`). Ошибочный
  путь `Storage_4Gb/youtube-monitor-0.1.3-arm64.tar` привёл к тому, что
  контейнер продолжил работать на старом образе 0.1.2.
- `/container/set file=...` на старом контейнере не меняет `name`/`tag`/
  `root-dir`/`image-id` — остаётся старый бинарник из старого root-dir.
  Обновлять только через остановку/удаление/`container/add` с новым
  версионным `name` и `root-dir`.
- `/container/stop` не блокирует выполнение до фактической остановки:
  `remove` сразу после `stop` даёт `failure: cannot remove running`. Нужно
  дождаться `S` в `/container/print`.
- Пока в списке два контейнера, нельзя делать `start`/`remove` по
  `[find where interface=veth-youtube]` — затронет оба (второй стартует/
  падает с `exited with status 1`, т.к. veth занят). Только по точному `name=`.
- Env-переменные и `veth-youtube` при пересоздании не трогаются
  (env-list `youtube-monitor` отдельный); если `YTM_VIDEO_URL` остался
  `jmRI3Ew4BvA`, сервис сам уйдёт на резервное видео.
- Проверка с LAN: `curl http://172.22.155.246:8000/status` → `status=ok`,
  есть `video_id` (`dQw4w9WgXcQ`), `speed_mbps`. Смотреть `/log/print where
  topics~"container"` при ошибках.
- После деплоя фиксировать факт/версию в `../vless-monitor/AGENTS.md`
  (§10 журнал развёртывания).

- Эмулятор/сборка arm64 и tar — см. §6. Готовый архив 0.1.3:
  `youtube-monitor-0.1.3-arm64.tar` (sha256
  `1de954e0cd47bc9312e2be6a8005686dce5b3442a17d4a7256e0820de2e0be78`).

## 8. Правила правок

- **Правило пользователя: после любых изменений — сразу `git commit` и
  `git push` в `origin` (текущая ветка), не дожидаясь отдельной просьбы.**
- Меняя поведение/конфиг/JSON — обновлять `README.md` и этот `AGENTS.md` в
  том же коммите; при изменении контракта — синхронно `vless-monitor`.
- Версионирование: при изменении поведения увеличивать минорную версию в
  именах образов/таров (сейчас `0.1.3`) и обновлять примеры в README.
- Не коммитить секреты/логи/рабочие бинарники и архивы (`youtube-monitor-cpp`
  и `*.tar` в `.gitignore`); готовый релизный tar оставлять рядом с файлами
  репозитория для загрузки на роутер.
- Не ломать лёгкий рантайм: не тащить Python/Node/yt-dlp в контейнер без
  крайней необходимости; бот-проверка YouTube сейчас лечится ретраями и
  резервными видео.

## 9. История версий

- `0.1.1`/`0.1.2` — базовая версия: один `YTM_VIDEO_URL`, клиент `VISIONOS`,
  без ретраев.
- `0.1.3` (2026-12-27) — ретраи при `LOGIN_REQUIRED`/`UNPLAYABLE`/нет ссылки
  со свежим Visitor ID, несколько видео в `YTM_VIDEO_URL`,
  `YTM_FALLBACK_VIDEOS` (встроенный резерв), `YTM_FETCH_ATTEMPTS`,
  запоминание последнего рабочего видео, поле `video_id` в `/status`.
