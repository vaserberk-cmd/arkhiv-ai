# Архив · ИИ — Проект 2026

Cloudflare Worker со статикой (Static Assets): сайт лежит в `public/`, серверная часть для `/api/*` — в `src/worker.js`.

```
wrangler.jsonc               настройки Worker (имя, статика, KV)
src/worker.js                /api/* → прокси к Gemini/Groq, Диску, оценки; остальное → статика
public/index.html            главная: лаборатория ИИ, методика, кнопка «Каталог»
public/catalog/index.html    каталог «Лицо, голос, кадр»: 19 папок, 44 файла «Проекта 2026»
public/catalog/transcripts.json  готовые расшифровки (пока пустой файл {})
```
Адреса: `/` — главная, `/catalog/` — каталог. Папка `src/` наружу не отдаётся, публично доступно только то, что лежит в `public/`.

## Деплой через GitHub и Cloudflare Workers

1. Загрузите содержимое этой папки в репозиторий на GitHub так, чтобы `wrangler.jsonc` лежал в корне.
2. В Cloudflare: **Workers & Pages → Create → Import a repository**, выберите репозиторий.
3. Настройки сборки:
   - **Project/Worker name**: `arkhiv-ai` (должно совпадать с `name` в `wrangler.jsonc`);
   - **Build command**: пусто;
   - **Deploy command**: `npx wrangler deploy`.
4. Нажмите **Save and Deploy**. Адрес будет вида `https://arkhiv-ai.ВАШ-АККАУНТ.workers.dev`.
5. Добавьте секреты: **Workers & Pages → arkhiv-ai → Settings → Variables and Secrets → Add**, тип **Secret**:
   - `GEMINI_API_KEY` — ключ Google AI Studio;
   - `GROQ_API_KEY` — ключ Groq (Whisper и текстовые модели).
6. Сделайте новый деплой (Deployments → Retry или новый коммит), чтобы секреты подхватились. В `wrangler.jsonc` стоит `keep_vars`, поэтому переменные из панели не стираются при деплое.

Свой домен: Settings → Domains & Routes → Add → Custom domain.

## Оценки экспертов (необязательно)
Без настройки оценки хранятся в памяти Worker и могут сбрасываться. Чтобы сохранялись:
1. Workers & Pages → KV → Create a namespace (например, `arkhiv-ratings`), скопируйте его ID.
2. В `wrangler.jsonc` раскомментируйте строку `kv_namespaces` и подставьте ID.
3. Закоммитьте изменение, Cloudflare задеплоит заново.
Не раскомментируйте строку с вымышленным ID: деплой с несуществующим KV завершится ошибкой.

## Локальный запуск
```
npx wrangler dev
```
Ключи для локальной проверки положите в файл `.dev.vars` (не коммитьте его):
```
GEMINI_API_KEY=...
GROQ_API_KEY=...
```

## Расшифровки в каталоге
На странице аудио- и видеозаписи есть блок «Расшифровка» и кнопка «Расшифровать запись»: файл берётся с Диска через `/api/drive-media`, уходит в `/api/whisper` (Groq) и показывается с таймкодами, статус «машинная». Результат сохраняется в браузере. Чтобы он стал виден всем, нажмите «Скачать JSON» и добавьте содержимое в `public/catalog/transcripts.json` в виде `{ "au-06": {...}, "vi-02": {...} }`.
Лимит Whisper около 25 МБ на файл: большие видео (Шукшин, Александров) нужно сначала сжать до звука. Формат MKV Groq не принимает. Расшифровки нужно сверять на слух.
