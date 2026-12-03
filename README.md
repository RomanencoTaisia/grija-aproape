# Grijă Aproape

Сайт: https://grija-aproape.grijaaproape.workers.dev

Помощь на дому для пожилых родителей в Кишинёве: главная страница, форма заявки и отправка заявок в Telegram.

## Как устроено
- `src/worker.js` — весь сайт (страницы, стили, скрипты) и серверная часть: курсы валют (`/rates`) и приём заявок.
- `wrangler.jsonc` — настройки Cloudflare Worker.

## Как обновлять
Репозиторий подключён к Cloudflare (Workers Builds). Любое изменение в ветке `main` автоматически выкладывается на сайт через 1–2 минуты.

Секреты `BOT_TOKEN` и `CHAT_ID` хранятся только в Cloudflare (Settings → Variables and Secrets), в репозитории их нет.
