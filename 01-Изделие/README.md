# 01. Изделие: исходный код сервиса COORD

Скопировано: 30.11.2026 из загруженного архива `secure-messaging-platform-COORD-develop`.

## Что это

Координационный сервис **COORD** платформы защищённого обмена сообщениями: принимает сообщения, шифрует их через крипто-модуль, хранит ключи в запечатанном виде, формирует PDF с подписью и проверяет подписи загруженных файлов. HTTP API, сессии и роли проксируются в Сервис учётных записей.

## Состав

| Каталог | Содержимое |
|---|---|
| `cmd/coord`, `cmd/healthcheck` | точки входа: сервис и healthcheck для distroless-образа |
| `internal/api` | маршрутизация, обработчики Dev A/Dev B, единый формат ошибок |
| `internal/httpx` | middleware: request-id, логи, recover, CORS, лимиты тела, JSON-ошибки |
| `internal/auth` | клиент introspect, проверка сессии и роли, прокси в Сервис учётных записей |
| `internal/messages`, `internal/methods`, `internal/opslog` | сообщения, методы шифрования, журнал операций |
| `internal/keys`, `internal/sealed`, `internal/cryptoclient`, `internal/pdfsig` | ключи, запечатывание, крипто-клиент, подпись PDF |
| `internal/config`, `internal/store`, `migrations` | конфигурация из окружения, хранилище PostgreSQL, миграции |
| `docs/`, `gitflow.md`, `README.md` | проектная документация и контракты |
| `.github/workflows/coord-ci.yml`, `Dockerfile`, `Makefile`, `.golangci.yml` | CI, сборка, линтер |

Объём: 82 файла `.go` (34 из них — тесты), около 14 600 строк; плюс миграции, конфигурация Docker, CI и документация.

## Сборка и проверки

```powershell
go build ./...          # сборка (Go 1.27)
go vet ./...            # статический анализ тулчейна
go test ./... -count=1  # тесты; для тестов хранилища нужен TEST_DSN (PostgreSQL)
make build              # сборка образом (вне стенда: Docker недоступен)
```

Запуск сервиса требует PostgreSQL (`DSN`), мастер-ключа (`MASTER_KEY`, 64 hex-символа) и адресов внешних сервисов (`ACCOUNTS_URL`, `CRYPTO_URL`) — см. `.env.example`.
