---
type: website-build
status: published
published: 2026-11-14
created: 2026-11-11
language: ru
visibility: private
---

# Сайт — сборка RU

Статический сайт по [[Practice/Context|Позиционирование и метод]] и [[Practice/BRAND|BRAND.md]]; визуальная система — [DESIGN.md](../DESIGN.md). С 2026-12-12 главная — для CEO и основателей («Деньги, люди и агенты», план — [`../ceo-site-plan.md`](../ceo-site-plan.md)), прежняя главная про менторинг переехала на `/mentoring/`. Страницы собирает Eleventy из `../src/` (как собирать — `../AGENTS.md`, «Сборка»): правьте исходники, а не HTML здесь. Только русская версия.

## Состав

- `index.html` — главная для CEO (исходник `../src/index.njk`): чернильный первый экран с портретом до краёв, блоки «Почему AI не дал роста», «Как я работаю», кейсы, опыт, первый шаг. Стили в самой странице, JS только для шапки.
- `mentoring/index.html` — менторинг руководителей (исходник `../src/mentoring/index.njk`): прежняя главная как есть — метод «Право управлять», кейсы менти, отзывы, лестница с ценами. Обложка для ссылок — `assets/img/og-mentoring.jpg` (исходник `../og-mentoring.html`).
- `assets/files/upravlyaemaya-ai-transformatsiya-razrabotki.pdf`, `assets/files/tekhnologiya-kotoraya-prinosit-vyruchku.pdf` — кейсы с главной, русские версии из `Practice/cases/*/*/exports/` в vault.
- `talks/index.html` — страница выступлений для организаторов: слайды, темы, форматы. Стили — подмножество `index.html`, JS только для шапки (как на главной). Новое выступление: добавить `<article class="talk">`, PDF положить в `assets/files/`, обновить `llms.txt` и `lastmod` в `sitemap.xml`.
- `forum/index.html` — страница форума «Равные» (с 2026-11-24): закрытая peer-группа технических руководителей, Владимир — модератор. Отдельный продукт со своим знаком «=»; материалы и карточка продукта — `Practice/products/forum/` в vault. Стили и разметка — в одном файле, JS только для шапки и пометок маркером. Из главной ведёт подвал.
- `assets/img/og-cover.jpg` — обложка для ссылок, 1200×630; исходник — [`../og-cover.html`](../og-cover.html). Пересборка из папки `website/`:
  `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --force-device-scale-factor=1 --window-size=1200,630 --virtual-time-budget=5000 --screenshot=og.png "file://$PWD/og-cover.html"`, затем `sips -s format jpeg -s formatOptions 88 og.png --out site/assets/img/og-cover.jpg`.
- `favicon.ico`, `site.webmanifest`, `assets/icons/` — фавикон «ВС» (Montserrat SemiBold, белое на #121212), иконки 32, 180, 192, 512.
- `assets/img/vladimir-semenyuk.jpg` — чёрно-белый портрет 880×1100 (из `Talks/2026-11-12-upskill-week/img/me.jpeg`), на `/mentoring/`.
- `assets/img/vladimir-semenyuk-ink.jpg` — тот же портрет, тени в цвет чернил (`../tools/portrait-ink-tone.swift`), на первом экране главной и в обложке.
- `assets/img/reviews/` — фото авторов отзывов (вырезаны из скриншота, 124×124; заменить исходниками).
- `assets/files/metanavyki-i-instrumenty.pdf` — раздатка к pmclub Upskill Week.
- `assets/files/vostrebovannost-menedzhera-v-krizis.pdf` — слайды pmclub Upskill Week (из `Talks/2026-11-12-upskill-week/v2/slides.pdf`).
- `assets/files/kogda-komanda-rastyot.pdf` — слайды воркшопа в Стратоплане 31.03.2026 (из `Talks/2026-03-31-stratoplan/slides.pdf`).
- `assets/files/kak-it-organizacii-stanovyatsya-ai-native.pdf` — слайды выступления на TechRec, разрешение на публикацию есть. С 2026-11-17 показываются на странице `talks/`; на главной нет: тема относится к технологическому консалтингу.

- Тесты для руководителей (`tests/`: PAEI и «Из какой позиции вы управляете», 2026-11-19 — 2026-12-12) удалены с сайта решением автора 2026-12-12; страницы, сборщик и проверки остались в истории git `semenyuk.pro-src` (последний коммит с ними — перед удалением).

## Подвал

Подвал одинаковый на всех страницах. Правила с 2026-11-22:

1. **Три группы с подписями** — по тому, зачем человек ищет ссылку: «Сайт» → «Написать» → «Читать». Под ними копирайт «© 2026 Владимир Семенюк». На широком экране группы стоят колонками, до 560 px — друг под другом.
2. **Сайт:** Советник CEO → Менторинг руководителей → Форум «Равные» → Заметки → Выступления (решение автора 2026-12-12; главная в подвале называется «Советник CEO»), всегда в этом порядке. Текущая страница — текст с `aria-current="page"`, не ссылка.
3. **Написать:** Telegram → vladimir@semenyuk.pro. Только личная связь.
4. **Читать:** Канал «Управление и Счастье» → Instagram → LinkedIn. Для тех, кто пока не готов написать. Канал — на всех страницах (до 2026-11-22 был строкой только на главной).
5. Набор ссылок один на всех страницах. Ссылки текстовые, без логотипов.
6. **Метрика:** у каждой ссылки «Написать» и «Читать» своя цель (`tg_write`, `email_write`, `tg_channel`, `ig_profile`, `li_profile`) и место `<страница>-footer`: `home`, `notes` (список заметок), `note` (заметка), `mentoring`, `talks`, `forum`.

Где подвал задан: один раз, `../src/_includes/site-foot.njk` и список страниц `../src/_data/site.json`. Меняете правило — обновите проверку в `../test/pages-built.test.mjs`: она сверяет группы, состав, порядок, цели и места на каждой странице. Новая страница получает подвал по этим правилам и добавляется в ту же проверку.

## Типографика

- Неразрывные пробелы после предлогов, союзов и частиц, между числом и словом, перед тире, в «им. Баумана».
- Кавычки «ёлочки», неразрывный дефис в «ТОП‑3».
- **Типограф** (npm `typograf`, с 2026-12-12) проходит по каждой странице Eleventy при сборке (`eleventy.config.mjs`): неразрывные пробелы, длинное тире, многоточие, «№ 3», «т. д.». Кавычки на целой странице он не трогает — парность считается через теги и уводит «…» за ссылку. Заметки он типографирует ещё при переносе (`tools/notes-import.mjs`, по строке, с кавычками), поэтому в заголовках и описаниях постов тире длинное; архив `Posts/published/` не меняется.
- **llms.txt и заметки:** ветку «Заметки» в «Разделах сайта» `notes-import.mjs` заменяет целиком — строку `- [Заметки](https://semenyuk.pro/notes/)` и строки под ней с отступом; служебных пометок в файле нет. В `sitemap.xml` блок заметок отмечен XML-комментариями `<!-- заметки -->`: их не видно и они нужны скрипту.
- `lang="ru"`, `text-wrap: balance` для заголовков и `pretty` для абзацев; автоматические переносы выключены.
- Шрифт: Onest (Google Fonts, кириллица). Трекинг: заголовки −3…−4%, текст −1%.

## Публикация: GitHub Pages + домен GoDaddy

Опубликован на https://semenyuk.pro 2026-11-14. Обновление: закоммитить изменения в репозитории `semenyuk.pro-src` (папка `Practice/website` vault) и запустить `./deploy-site.sh` — он выкладывает папку `site/` в репозиторий `semenyuk.pro`. Настройка ниже нужна только при переносе на новый репозиторий или домен.

**Версии файлов.** Скрипты и стили подключаются с версией по содержимому: `site.js?v=886532d0`. Изменился файл — изменилась версия, и браузеры не берут старую копию из кеша. Версии проставляет `node tools/stamp-assets.mjs` из папки `website/` (`npm run build` делает это сама). Правили `.js` или `.css` без сборки — запустите эту команду перед коммитом. Если версии устарели, `deploy-site.sh` остановит публикацию и подскажет команду. Новую страницу можно писать с обычными адресами (`src="../assets/site.js"`): версию допишет та же команда.

Домен: `semenyuk.pro` (заменяет прежний advisory-сайт). В папке уже есть `CNAME` и `.nojekyll`.

### GitHub

1. Создать публичный репозиторий, например `semenyuk.pro`.
2. Add file → Upload files → перетащить **содержимое** этой папки (не саму папку; `.DS_Store` не нужен). Скрытые `CNAME` и `.nojekyll` в Finder: Cmd+Shift+.
3. Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save.
4. Custom domain: `semenyuk.pro` → Save.

### GoDaddy → DNS → Manage DNS

Удалить старые A-записи `@` и CNAME `www`, а также Forwarding, если включён. **MX и TXT для почты не трогать.**

| Тип | Имя | Значение |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | `<github-логин>.github.io` |

### После

- Через 10 минут — несколько часов GitHub проверит DNS. Включить **Enforce HTTPS** в Settings → Pages.
- Рекомендуется подтвердить домен: GitHub → Settings (профиль) → Pages → Add a domain → добавить выданную TXT-запись в GoDaddy.
- Если старый сайт был в Framer, отвязать там кастомный домен.

## Аналитика: Яндекс.Метрика

Счётчик `114369053` стоит на всех страницах: из `../src/_includes/metrika.njk`, код в `<head>`, `<noscript>` сразу после `<body>`. Включены Вебвизор, карта кликов, точный показатель отказов и учёт внешних ссылок. Проверено локально 2026-11-19: просмотр и цели доходят.

Кнопки Telegram в основном содержании ведут на ссылки Telegram с готовым первым сообщением (с 2026-11-24): менторинг (`mentoring-nav`, `mentoring-hero`, `mentoring-cases`, `mentoring-final`; до 2026-12-12 — `home-*`) — `https://t.me/m/vhmSdM8_ZGRi`, сообщение про разбор; «Равные» (`forum-nav`, `forum-hero`, `forum-pilot`, `forum-final`) — `https://t.me/m/B6ALIm6YOTIy`, сообщение про форум. Ссылки создаются в Telegram и там же меняется текст. Главная для CEO (`home-nav`, `home-hero`, `home-cases`, `home-final`), подвал и выступления ведут на личный профиль `https://t.me/vladimirsemenyuk` без готового текста.

Цели — JS-события. Места в подвале — по правилам раздела «Подвал». Ссылка с атрибутами `data-goal` и `data-place` при клике отправляет цель с параметром `place`:

- `tg_write` — «Написать в Telegram»: `home-nav`, `home-hero`, `home-cases`, `home-final`, `mentoring-nav`, `mentoring-hero`, `mentoring-cases`, `mentoring-final`, `talks-nav`, `talks-final`, `notes-nav`, `note-nav`, `note-final`, `forum-nav`, `forum-hero`, `forum-pilot`, `forum-final`, `*-footer`;
- `tg_channel` — переход в канал «Управление и Счастье»: `*-footer`;
- `email_write` — письмо: `home-hero`, `home-final`, `mentoring-hero`, `forum-join`, `*-footer`;
- `ig_profile` — переход в профиль Instagram: `*-footer`. Ссылка текстовая, без логотипа Instagram или Meta;
- `li_profile` — переход в профиль LinkedIn: `home-hero`, `home-final` (с 2026-12-12), `note-source` — ссылка на исходный пост в LinkedIn под заметкой (с 2026-12-12), `*-footer` (с 2026-11-22). Цель нужно создать в Метрике: JS-событие `li_profile`;

**Новая страница** в `../src/` получает счётчик из раскладки сама. Страница вне Eleventy — скопировать из `index.html` блок от комментария `<!-- Яндекс.Метрика ... -->` до `</script>` перед `</head>` и строку `<noscript>` сразу после `<body>`. Без этого `deploy-site.sh` остановит публикацию и назовёт страницу без счётчика.

Новая кнопка связи получает те же атрибуты. В интерфейсе Метрики цели создаются вручную: «Цели → JavaScript-событие», идентификатор как выше.

Ссылки для профилей (источник визита):

- Instagram: `https://semenyuk.pro/?utm_source=instagram&utm_medium=profile`
- LinkedIn: `https://semenyuk.pro/?utm_source=linkedin&utm_medium=profile`
- Threads: `https://semenyuk.pro/?utm_source=threads&utm_medium=profile`
- Telegram-канал: `https://semenyuk.pro/?utm_source=telegram&utm_medium=channel`
- YouTube, шапка канала: `https://semenyuk.pro/?utm_source=youtube&utm_medium=profile`
- YouTube, описание выпуска: `https://semenyuk.pro/?utm_source=youtube&utm_medium=video&utm_campaign=<дата-тема>`
- Ссылка в конкретном посте: добавить `&utm_campaign=<дата-тема>`, например `2026-11-23-delegirovanie`.

Ссылка `t.me/vladimirsemenyuk` не передаёт источник, поэтому на вводном звонке спрашивать «откуда узнали» и записывать ответ в карточку лида.

## Открытые вопросы

- EN-версия — позже.
