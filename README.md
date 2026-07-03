# Linux 7 — Варіант A: Аналіз життєвого циклу контейнера

Лабораторна робота: запуск простого HTTP-застосунку в Docker та аналіз його як Linux-процесу.

## 1. Запуск

```bash
docker run -d --name lifecycle-demo -p 8080:8080 python:3.12-slim python -m http.server 8080
```

**Результат:**

```
CONTAINER ID   NAMES            STATUS   PORTS
bde6bc2a0a3d   lifecycle-demo   Up       0.0.0.0:8080->8080/tcp
```

Перевірка: `curl http://localhost:8080/` → HTTP 200.

---

## 2. Процес (PID 1)

У slim-образі немає `ps`, тому використано `docker top` та `/proc/1`:

```bash
docker top lifecycle-demo -eo pid,ppid,user,stat,cmd
```

```
PID    PPID   USER   STAT   CMD
457    433    root   Ss     python -m http.server 8080
```

```bash
docker exec lifecycle-demo cat /proc/1/cmdline   # python -m http.server 8080
docker exec lifecycle-demo readlink /proc/1/exe    # /usr/local/bin/python3.12
docker exec lifecycle-demo cat /proc/1/status      # Name: python, Pid: 1, PPid: 0
```

### Чому саме він PID 1?

Docker запускає команду з `CMD`/`ENTRYPOINT` як **перший процес** у новому PID namespace контейнера. Без init-системи (`tini`, `dumb-init`) саме `python -m http.server 8080` стає PID 1 — головним процесом контейнера.

**Що визначає життя контейнера:** контейнер «живе», поки працює PID 1. Коли PID 1 завершується, контейнер переходить у стан `exited`.

---

## 3. Завершення

```bash
docker stop lifecycle-demo
```

**Результат:**

```
ExitCode: 137
Status:   exited
```

### Який сигнал отримує процес?

| Етап | Сигнал | Дія |
|------|--------|-----|
| 1 | **SIGTERM (15)** | Docker просить процес завершитися |
| 2 (після `--stop-timeout`, за замовч. 10 с) | **SIGKILL (9)** | Примусове завершення |

**Exit code 137** = 128 + 9 → процес був убитий **SIGKILL** (Python `http.server` не завершився акуратно після SIGTERM).

### Якщо процес ігнорує SIGTERM

```bash
docker run -d --name ignore-demo --stop-timeout 3 alpine sh -c \
  "trap 'echo caught TERM' TERM; echo PID1 started; while true; do sleep 1; done"

docker stop ignore-demo
docker logs ignore-demo
```

```
PID1 started
caught TERM
```

Trap спрацював, але цикл `while true` продовжився → через 3 с Docker надіслав **SIGKILL** → **ExitCode: 137**.

Після `docker stop` браузер показує `ERR_CONNECTION_REFUSED`, бо на порту 8080 більше нічого не слухає. Перезапуск: `docker start lifecycle-demo`.

---

## 4. Логи

```bash
curl http://localhost:8080/
docker logs lifecycle-demo
```

```
172.17.0.1 - - [03/Jul/2026 21:51:10] "GET / HTTP/1.1" 200 -
```

### Звідки беруться логи?

- Python `http.server` пише access-log у **stdout**.
- Docker перехоплює **stdout/stderr** PID 1 через logging driver (за замовч. `json-file`).
- `docker logs` читає ці збережені потоки — це не окремі файли всередині контейнера, а захоплений вивід головного процесу.

---

## Підсумок

| Питання | Відповідь |
|---------|-----------|
| Що тримає контейнер живим? | Процес PID 1 (`python -m http.server`) |
| Чому він завершився? | `docker stop` → SIGTERM → SIGKILL → exit 137 |
| Де «ps»? | `docker top` або `/proc/1/*` |

## Корисні команди

```bash
# Запуск
docker run -d --name lifecycle-demo -p 8080:8080 python:3.12-slim python -m http.server 8080

# Процеси
docker top lifecycle-demo -eo pid,ppid,user,stat,cmd

# Зупинка та логи
docker stop lifecycle-demo
docker logs lifecycle-demo

# Очищення
docker rm lifecycle-demo ignore-demo
```
