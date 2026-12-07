# Telegram WEB-прокси: как поднять свой и не наступить на грабли (2026)

[English version below ↓](#english)

С августа 2026 в Telegram появился новый тип прокси — **WEB**. Трафик MTProto идёт внутри обычного HTTPS/WebSocket к сайту, поэтому для провайдера такой прокси выглядит как посещение сайта. Ниже — практические заметки после месяца эксплуатации своего WEB-прокси для пользователей из России: что работает, что ломается и какие настройки реально влияют на скорость.

> Хотите сначала просто попробовать, как это работает? Наш публичный сервер для проверки: **[fern76.kalbas.com.vn](https://fern76.kalbas.com.vn/)** — `tg://webproxy?server=fern76.kalbas.com.vn&secret=9fc8d7d1aeee614bd5fa3b760da44dd3`

## Клиенты

| Клиент | Поддержка WEB-прокси |
|---|---|
| Telegram Desktop (Windows, macOS, Linux) | с 7.1.x (август 2026) |
| Telegram для Android | с 12.10.4 (сентябрь 2026), раньше — в бете |
| Telegram для iPhone | с 13.0 (8 октября 2026) |

Подключение — ссылкой `tg://webproxy?server=<домен>&secret=<32 hex>` или вручную: тип прокси **WEB**, сервер и секрет. Порт не указывается — только 443.

⚠️ Ссылку вида `https://t.me/webproxy?...` в браузере не давайте: веб-версия t.me пока не знает этот маршрут и показывает посторонний канал с таким именем.

## Как это устроено

```
Telegram (WebView) ──HTTPS/WSS──> обратный прокси (TLS) ──HTTP──> tproxy-server ──> MTProxy ──> Telegram DC
```

- **[telegramdesktop/tproxy-server](https://github.com/telegramdesktop/tproxy-server)** — официальный релей: отдаёт страницу-мост, которую клиент открывает в скрытом WebView, и переносит потоки MTProto поверх HTTPS или WebSocket.
- За ним — обычный **MTProxy** (официальный `mtproto-proxy`); рекламный тег спонсора (`-P` от @MTProxyBot) работает как обычно.
- На домене должен быть обычный сайт: всем, кто пришёл без секрета, tproxy-server отдаёт `public_dir` или `public_upstream`.

## Грабли, на которые мы наступили

### 1. Из России до зарубежного хостинга HTTPS может не доходить вообще

С московского VPS запрос к серверу в Hetzner отдавал **0 байт** (соединение открывается, данные не идут). Поэтому нужна точка входа внутри России: обратный прокси, который принимает HTTPS и ходит к вашему серверу. Мы используем российскую анти-DDoS-платформу с бесплатным тарифом; подойдёт и свой VPS в РФ с туннелем наружу.

### 2. JS-проверка («проверка браузера») убивает WEB-прокси

Многие анти-DDoS по умолчанию включают JS-challenge. Для WEB-прокси это фатально:
- страница моста открывается **во фрейме** с локальной страницы `http://127.0.0.1:*` (см. `frame-ancestors` в её CSP) — cookie челленджа там сторонняя и не ставится;
- запросы моста к API идут с `credentials: 'omit'` — cookie не передаётся даже если она есть.

Итог — бесконечный челлендж и 425/503 на `/api/v1/*`. JS-проверку (или весь «AntiDDoS») для этого домена нужно выключить. Проверить можно эмуляцией: страница на `127.0.0.1`, в ней `<iframe src="https://домен/?bridge=...">`.

### 3. `max_sessions_global` съедает весь буфер

tproxy-server резервирует под **каждую возможную** сессию служебный буфер:
`(16 + max_streams_per_session × 3) × 268 байт` ≈ **107 КБ** при `max_streams_per_session = 128`.
Этот резерв вычитается из `max_pending_global` для всех сессий сразу. При `max_sessions_global = 10000` и `max_pending_global = 1 ГБ` на реальные данные всех пользователей оставалось **~1,6 МБ**: `tproxy_limit_hits_total` рос тысячами в минуту, медиа зависало, клиенты переподключались.

Правило: `max_pending_global` ≥ `max_sessions_global × 107 КБ` + запас на данные. Мы поставили 25 000 сессий и 4 ГБ — лимиты в ноль. Это верхняя граница учёта, а не реальное потребление памяти.

### 4. За обратным прокси «лимит на IP» становится общим потолком

Все клиенты приходят к релею с адресов обратного прокси (через `X-Forwarded-For` от Caddy/nginx). Значит `max_sessions_per_ip = 256` фактически ограничивает **всех пользователей вместе** несколькими сотнями. Либо `0`, либо передавайте реальный IP клиента, если ваш фронт это умеет.

### 5. `carrier_mode: websocket` вместо `https`

По умолчанию профиль работает в режиме `https`: один POST и один long-poll на сессию, стоп-и-жди. Переключение на `"carrier_mode": "websocket"` в `profiles.json` (ссылка и секрет те же, клиенты переподключаются сами) дало нам примерно **в 3–6 раз больше пропускной способности на сессию**. Обратный прокси должен пропускать `Upgrade: websocket` и не рвать простаивающие соединения (проверьте 100+ секунд тишины).

`websocket-lanes` ещё лучше изолирует медиа от чата, но в WebKit (iOS/macOS) рукопожатия WebSocket сериализуются — при проблемах на iPhone используйте обычный `websocket`.

### 6. Домен блокируют по SNI — вместе с поддоменами

Наш первый домен продержался около 4 недель и попал в реестр. ТСПУ режет TLS по имени: любой поддомен заблокированного домена тоже не открывается, к любому IP. Сервер можно оставить тем же — нужен новый домен, никак не связанный со старым. Держите запасной домен и отдельный экземпляр релея под каждое имя: подпись моста (`bridge=`) — это HMAC от имени хоста, так что один экземпляр обслуживает ровно один `public_hostname`.

## Мониторинг

tproxy-server отдаёт метрики на `admin_listen` (`/metrics`): `tproxy_sessions_live`, `tproxy_streams_live`, `tproxy_bytes_down_total`, `tproxy_pending_bytes`, `tproxy_limit_hits_total`. Если пользователи жалуются на тормоза — первым делом смотрите `limit_hits` и `pending_bytes`.

---

<a id="english"></a>
# Telegram WEB proxy: running your own, and the pitfalls (2026)

Since August 2026 Telegram supports a new proxy type, **WEB**: MTProto travels inside ordinary HTTPS/WebSocket to a website, so to the network it looks like a site visit. Notes from a month of running one for users in Russia.

> Want to try it first? Our public test server: **[fern76.kalbas.com.vn](https://fern76.kalbas.com.vn/)** — `tg://webproxy?server=fern76.kalbas.com.vn&secret=9fc8d7d1aeee614bd5fa3b760da44dd3`

**Clients:** Telegram Desktop 7.1+, Telegram for Android 12.10.4+, Telegram for iPhone 13.0+ (8 Oct 2026). Use `tg://webproxy?...` links; `https://t.me/webproxy?...` currently opens an unrelated channel in browsers.

**Architecture:** Telegram (WebView) → HTTPS/WSS → reverse proxy (TLS) → [tproxy-server](https://github.com/telegramdesktop/tproxy-server) → stock MTProxy → Telegram DCs.

**Pitfalls:**
1. **No direct path from Russia to some foreign hosts.** HTTPS from a Moscow VPS to a Hetzner box delivered 0 bytes. You need an entry point inside Russia (a reverse proxy / anti-DDoS edge, or a VPS with a tunnel out).
2. **JS challenges break the bridge.** The bridge page runs in an iframe under `http://127.0.0.1:*` and fetches with `credentials: 'omit'`, so challenge cookies never apply. Disable the JS challenge for this hostname.
3. **`max_sessions_global` eats the pending budget.** Each *possible* session reserves ≈107 KB of control buffer (with 128 streams per session) out of `max_pending_global`. 10,000 sessions with 1 GB left ~1.6 MB for real data: `tproxy_limit_hits_total` exploded and media stalled. Keep `max_pending_global ≥ max_sessions_global × 107 KB` plus headroom.
4. **Per-IP limits become a global cap** behind a reverse proxy, since every client arrives from the proxy's addresses.
5. **Use `"carrier_mode": "websocket"`** instead of the default `https` long-poll: roughly 3–6× more throughput per session for us. Make sure the front passes WebSocket upgrades and keeps idle connections open. Prefer plain `websocket` over `websocket-lanes` if iOS/macOS clients struggle (WebKit serializes handshakes).
6. **Domains get blocked by SNI, subdomains included.** Keep a spare unrelated domain; one tproxy-server instance per `public_hostname` (the bridge capability is an HMAC of the hostname).

**Monitoring:** `/metrics` on `admin_listen` — watch `tproxy_limit_hits_total` and `tproxy_pending_bytes` first when users report lag.

---

Лицензия текста: CC BY 4.0. Обновления и свежие прокси с проверкой из России — Telegram-канал [@vnespiska](https://t.me/vnespiska).
