# Прогресс: стиль MD3 для Shikimori

## Цель и требования (кратко)
Создать пользовательский CSS-стиль для сайта Shikimori в эстетике **Material Design 3 (Material You)** для подключения через `@import url()` в настройках профиля:
- Seed-цвет: `#6750A4`, все цветовые роли вынесены в единый блок `:root` для простой замены палитры.
- Тёмная тема по умолчанию, светлая — отдельным подключаемым файлом (`css/theme-light.css`).
- Обложка профиля (`--user-cover`) и фоновое изображение (`--user-background`) не используются — чистый MD3-интерфейс на уровнях поверхностей.
- Шкала скруглений MD3: `4 / 8 / 12 / 16 / 28 px` и `9999px` (pill/круглые кнопки).
- Типографика MD3 (`display`, `headline`, `title`, `body`, `label`), шрифт `Roboto`.
- Иерархия поверхностей (`surface-container-*`) вместо тяжёлых теней.
- Состояния `hover` / `focus` / `pressed` через полупрозрачные state layers.
- Плавные переходы с поддержкой `prefers-reduced-motion`.
- Контраст текста не ниже WCAG AA (≥ 4.5:1).
- Обязательная мобильная версия через `@media`.
- Строго реальные селекторы Shikimori (из эталонных стилей E-design и shiki-theme либо из HTML пользователя); `!important` — только там, где без него не перебить стили сайта.

## Палитра и переменные (значения цветов, скругления, типографика)
### Цветовые роли MD3 (Seed `#6750A4`, проверено WCAG AA)
| Роль | Тёмная (по умолчанию) | Светлая (`theme-light.css`) |
|---|---|---|
| `--md-sys-color-primary` / `on-primary` | `#D0BCFF` / `#381E72` (7.71:1) | `#6750A4` / `#FFFFFF` (6.44:1) |
| `--md-sys-color-primary-container` / `on-primary-container` | `#4F378B` / `#EADDFF` (7.23:1) | `#EADDFF` / `#21005D` (13.32:1) |
| `--md-sys-color-secondary` / `on-secondary` | `#CCC2DC` / `#332D41` (7.74:1) | `#625B71` / `#FFFFFF` (6.45:1) |
| `--md-sys-color-secondary-container` / `on-secondary-container` | `#4A4458` / `#E8DEF8` (7.19:1) | `#E8DEF8` / `#1D192B` (13.24:1) |
| `--md-sys-color-tertiary` / `on-tertiary` | `#EFB8C8` / `#492532` (7.75:1) | `#7D5260` / `#FFFFFF` (6.47:1) |
| `--md-sys-color-tertiary-container` / `on-tertiary-container` | `#633B48` / `#FFD8E4` (7.20:1) | `#FFD8E4` / `#31111D` (13.18:1) |
| `--md-sys-color-error` / `on-error` | `#F2B8B5` / `#601410` (7.66:1) | `#B3261E` / `#FFFFFF` (6.54:1) |
| `--md-sys-color-error-container` / `on-error-container` | `#8C1D18` / `#F9DEDC` (7.17:1) | `#F9DEDC` / `#410E0B` (12.77:1) |
| `--md-sys-color-surface` | `#141218` | `#FEF7FF` |
| `--md-sys-color-surface-dim` / `surface-bright` | `#141218` / `#3B383E` | `#DED8E1` / `#FEF7FF` |
| `--md-sys-color-surface-container-lowest` | `#0F0D13` | `#FFFFFF` |
| `--md-sys-color-surface-container-low` | `#1D1B20` | `#F7F2FA` |
| `--md-sys-color-surface-container` | `#211F26` | `#F3EDF7` |
| `--md-sys-color-surface-container-high` | `#2B2930` | `#ECE6F0` |
| `--md-sys-color-surface-container-highest` | `#36343B` | `#E6E0E9` |
| `--md-sys-color-on-surface` / `on-surface-variant` | `#E6E0E9` / `#CAC4D0` | `#1D1B20` / `#49454F` |
| `--md-sys-color-outline` / `outline-variant` | `#938F99` / `#49454F` | `#79747E` / `#CAC4D0` |
| `--md-sys-color-inverse-surface` / `inverse-on-surface` / `inverse-primary` | `#E6E0E9` / `#322F35` / `#6750A4` | `#322F35` / `#F5EFF7` / `#D0BCFF` |

### Статусы списков Shikimori (гармонизированы под MD3)
- `watching`: `#9ECAFF` / контейнер `#00497D` / текст `#D1E4FF` (светлая: `#0061A4` / `#D1E4FF` / `#001D36`)
- `completed`: `#A6D388` / контейнер `#2B4F19` / текст `#C1F0A2` (светлая: `#3B6926` / `#C1F0A2` / `#0A2000`)
- `planned`: `#D0BCFF` / контейнер `#4F378B` / текст `#EADDFF` (светлая: `#6750A4` / `#EADDFF` / `#21005D`)
- `on-hold`: `#EBC16C` / контейнер `#5D4200` / текст `#FFDEA1` (светлая: `#79590C` / `#FFDEA1` / `#261900`)
- `dropped`: `#F2B8B5` / контейнер `#8C1D18` / текст `#F9DEDC` (светлая: `#B3261E` / `#F9DEDC` / `#410E0B`)
- `rewatching`: `#80D5D4` / контейнер `#004F50` / текст `#9CF1F0` (светлая: `#006A6A` / `#9CF1F0` / `#002020`)

### State Layers
- Hover: `8%` (`0.08`), Focus: `12%` (`0.12`), Pressed: `12%` (`0.12`), Dragged: `16%` (`0.16`), Disabled: `38%` контент / `12%` контейнер.
- Реализованы через RGBA-переменные `--md-state-*` (в том числе через `background-image: linear-gradient(...)` поверх базового фона кнопок).

### Скругления MD3 (`--md-sys-shape-corner-*`)
- `none`: `0px`, `extra-small`: `4px`, `small`: `8px`, `medium`: `12px`, `large`: `16px`, `extra-large`: `28px`, `full`: `9999px`.

### Типографика MD3 (`Roboto`)
- Шрифт: `--font-main` / `--md-sys-typescale-font` = `"Roboto", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`.
- Display: `57/64` (`400`), `45/52` (`400`), `36/44` (`400`).
- Headline: `32/40` (`400`), `28/36` (`400`), `24/32` (`400`).
- Title: `22/28` (`400`), `16/24` (`500`), `14/20` (`500`).
- Body: `16/24` (`400`), `14/20` (`400`), `12/16` (`400`).
- Label: `14/20` (`500`), `12/16` (`500`), `11/16` (`500`).

### Переходы (`Motion`)
- Кривая: `--md-sys-motion-easing-standard: cubic-bezier(0.2, 0, 0, 1)`.
- Длительности: `short: 150ms`, `medium: 250ms`, `long: 400ms` (обнуляются в `@media (prefers-reduced-motion: reduce)`).

## Структура файлов (что в каком CSS лежит)
- `css/01-tokens.css` — подключение шрифта Roboto (`@font-face`), палитра MD3 (тёмная по умолчанию), шкала скруглений, типографика, отступы, переходы, `prefers-reduced-motion`. *(готово)*
- `css/theme-light.css` — отдельный подключаемый файл светлой темы MD3 (переопределяет только цветовые переменные и state layers). *(готово)*
- `css/02-base-header-controls.css` — базовые стили, холст `.l-page`, заголовки секций, шапка `.l-top_menu-v2` и подменю `.submenu`, глобальный поиск `.global-search`, кнопки (Filled / Tonal / Text / Segmented), выпадающий список статуса `.b-add_to_list`, поля ввода/формы/чекбоксы/select, диалоги `.b-modal`, всплывающие тултипы `.tooltip-inner` и `.tipsy`, тосты `#toast-container`, пагинация `.pagination` / `.b-pages` / `.b-postloader` и подвал `.l-footer`. *(готово)*
- `css/03-catalog-title.css` — карточки аниме и манги `.b-catalog_entry`, статус-бейджи `.b-anime_status_tag`, чипы-теги `.b-tag` / `.tag-link`, фильтры каталога (классические `.b-block_list` и современные мультиселекты `.c-ms-field` / `.c-ms`), страница тайтла `.b-db_entry`, рейтинги `.b-rate`, графики `.bar.horizontal` и сайдбар `.b-animes-menu`. *(готово)*
- `css/04-profile-lists.css` — профиль пользователя `.p-profiles` / `.profile-head` / `.c-brief` / `.c-history` / `.c-additionals`, статистика списков `.b-stats_bar`, шкала времени `.lifetime`, график активности `.activity`, друзья/клубы/достижения `.b-user` / `.b-club` / `.b-achievement`, списки пользователя `.p-user_rates-index` / `.b-table` / `.list-lines` / `.list-posters`, сравнение списков `.p-userlist_comparer` и настройки `.p-profiles-edit`. *(готово)*
- `css/05-forum-comments.css` — форум и сайдбар `.p-topics` / `.b-forums` / `.block2`, карточки топиков `.b-topic-preview` / `.b-topic-minified` / `.b-status-line` / `.b-footer_vote`, новостные карточки главной `.b-news_wall-topic` / `.b-news_line-topic`, комментарии `.b-comments` / `.b-comment` / `.b-replies` / `.b-mention` / загрузчики / `.b-height_shortener`, маркеры `.*_marker`, BB-коды (`.b-quote`, `.b-quote-v2`, `.b-spoiler`, `.b-spoiler_block`, `.b-code-v2`, `code.b-code_inline`, `.b-poll`), редактор `.b-shiki_editor` и диалоги/ЛС `.p-dialogs` / `.p-messages` / `.b-dialog` / `.b-message`. *(готово)*
- `css/06-mobile.css` — мобильная и планшетная версия через `@media` (`1024px`, `959px`, `767px`, `480px`): мобильный поиск `.is-search-mobile`, кнопка и выдвижная панель `.menu-toggler` / `.l-menu`, адаптация слайдеров главной `.mobile-slider-prev/next`, горизонтальная лента `.b-hot_topics-v2`, скрытие бокового `.b-feedback`, увеличенные зоны нажатия (40–44px), компактные карточки, таблицы списков, профиль, комментарии, цитаты и редактор. *(готово)*
- `css/addons/slider-grid.css` — опциональный аддон MD3: сетка мини-слайдеров 16:9 для блока «Обо мне» (аналог `q10-05`, классы `.id-01`, 1–5 в ряд). *(готово)*
- `css/addons/mega-slider.css` — опциональный аддон MD3: широкий мега-слайдер 16:9 до 1000px для блока «Обо мне» (аналог `q10-06`, классы `.id-0`). *(готово)*
- `main.css` — точка входа через `@import url(...)` (включает все этапы 1–6). *(обновлён)*
- `progress.md` — трекер прогресса и контекста проекта.

## Этапы (чек-лист: [x] готово, [ ] не готово)
- [x] Этап 1: Палитра, переменные и план файлов
- [x] Этап 2: Базовые стили, шапка, поиск, кнопки, поля, выпадающие списки, диалоги, пагинация, подвал
- [x] Этап 3: Карточки аниме/манги и страница тайтла
- [x] Этап 4: Профиль и списки пользователя
- [x] Этап 5: Форум, комментарии, новости и личные сообщения
- [x] Этап 6: Мобильная версия

## Проверенные селекторы (какой элемент каким селектором оформлен)
- **Холст, скролл и базовые элементы**: `html`, `body`, `.l-page`, `.l-page::before`, `.page_background_color`, `.body_background`, `.b-edit_styles .page_border`, `a`, `.b-link`, `.b-js-link`, `.b-js-action`, `hr`, `html.turbolinks-progress-bar::before`, `.turbolinks.turbolinks-progress-bar::before`, `.b-ajax`, `.l-content.ajax_request::before`, `.b-breadcrumbs`, `.b-nothing_here`, `.b-errors`, `.b-hot_topics-v2`, `.b-feedback .marker-positioner .marker-text`, `.p-dashboards-show .v2 .fc-user-sections .f-user .devise`
- **Заголовки и плавающие опции**: `header.head h1`, `header.head h2`, `header.head .notice`, `header.head .misc`, `header.head h1 a.back`, `header.head h2 a.back`, `.headline`, `.midheadline`, `.subheadline`, `.mischeadline`, `.linkheadline`, `.b-options-floated`, `.misc-links`
- **Шапка и меню**: `.l-top_menu-v2`, `.logo-container`, `.logo-container .glyph`, `.logo-container .logo`, `.menu-dropdown`, `.submenu-triangle`, `.menu-icon`, `.menu-icon.mail::after`, `.menu-icon.contest::after`, `.menu-dropdown.profile > span[data-unread_count]::after`, `.icon-avatar img`, `.avatar > img`, `.l-top_menu-v2 .submenu`, `.submenu > .legend`, `.submenu > a`
- **Глобальный поиск**: `.l-top_menu-v2 .global-search`, `.l-top_menu-v2.is-search-focus`, `.global-search input`, `.search-marker`, `.clear`, `.hotkey-marker`, `.search-results`, `.search-mode`, `.b-db_entry-variant-list_item`, `.nothing_found`
- **Кнопки и прокрутка наверх**: `.b-button`, `.b-button.blue`, `.b-button[data-tab-switch]`, `.b-link_button`, `.b-link_button.dark`, `.b-link_button.dark-2`, `.b-link_button.maxi`, `.b-form input[type="submit"]`, `.b-form .cancel`, `.b-form a.remove`, `.b-shiki_editor footer input[type="submit"]`, `.b-shiki_editor footer .preview`, `.b-shiki_editor footer .unpreview`, `.b-shiki_editor footer .cancel`, `.b-shiki_editor footer .hide`, `.b-poll .poll-actions .vote`, `.b-poll .poll-actions .abstain`, `.b-to-top`, `.b-to-top .slide`, `.b-to-top .arrow`
- **Выпадающий список статуса тайтла**: `.b-add_to_list`, `.b-add_to_list.expanded`, `.trigger`, `.add-trigger`, `.edit-trigger`, `.trigger-arrow`, `.plus`, `.edit`, `.expanded-options`, `.option`, `.remove-trigger`, модификаторы `.planned`, `.watching`, `.rewatching`, `.completed`, `.on_hold`, `.dropped`
- **Поля ввода и формы**: `.b-input`, `.b-input label`, `.b-input .hint`, `.b-input input`, `.b-input textarea`, `.b-input select`, `.subheadline-input`, `.b-collection_search .field input`, `.b-shiki_editor .body .editor textarea`, `select`, `textarea`, `input[type="checkbox"]`, `input[type="radio"]`, `.b-radio`, `.vue-tags-input`, `.ti-tag`, `.b-edit_styles`, `.CodeMirror`, `.b-form.green-form`
- **Диалоги, всплывающие окна и тосты**: `.b-shade`, `.b-modal > .inner`, `.b-modal .subheadline`, `.popup-content`, `.tooltip-inner`, `.tooltip-arrow`, `.tooltip-inner .close`, `.b-catalog_entry-tooltip`, `.b-height_shortener .shade`, `.tipsy`, `.tipsy-inner`, `.tipsy-arrow`, `#toast-container`, `.toast`, `.toast-success`, `.toast-error`
- **Пагинация и подвал**: `.pagination`, `.pagination .link`, `.p-animes_collection-index .pagination`, `.p-mangas_collection-index .pagination`, `.pagination .no-hover`, `.b-pages`, `.b-show_more`, `.b-show_more-more .hide-more`, `.b-postloader`, `.l-footer`, `.l-footer .copyright`, `.l-footer .links a`
- **Карточки, статусы и теги (Этап 3)**: `.b-catalog_entry`, `.cover`, `.image-decor`, `.image-cutter`, `.title`, `.misc`, статусные модификаторы `.planned` / `.watching` / `.rewatching` / `.completed` / `.on_hold` / `.dropped`, `.b-anime_status_tag` (все модификаторы статусов/разделов), `.b-tag`, `a.b-tag`, `.f-tags .tags .tag-link`
- **Фильтры каталога (Этап 3)**: `.b-collection-filters .block`, `.b-block_list li` (`.selected`, `.excluded`), `.b-header_filters`, `.b-list_switchers .switcher`, `.b-collection_search`, современные мультиселекты `.c-ms-field`, `.c-ms-title`, `.c-filter-select`, `.c-ms-control`, `.c-ms-placeholder`, `.c-ms-caret`, `.c-ms-dropdown`, `.c-ms-options`, `.c-ms-option`
- **Страница тайтла (Этап 3)**: `.b-db_entry`, `.c-poster img`, `.c-image img`, `.b-subposter-action`, `.b-entry-info`, `.additional-links`, `.other-names`, `.more-info`, `.b-rate` (`.score-value`, `.score-notice`, `.stars`), `.c-description`, `.b-text_with_paragraphs`, `.b-image`, `.b-video`, `.b-db_entry-variant-list_item`, `.b-db_entry-note`, `.b-animes-menu`, `.b-favoured`, `.bar.horizontal` (`.s0`–`.s3`, `.x_label`, `.value`), `.menu-topics-block a.entry`, `.friend-rate`
- **Профиль и достижения (Этап 4)**: `.p-profiles .profile-head`, `.c-brief .avatar img`, `.profile-actions > a`, `.c-additionals`, `.c-history` (`.entry`, `.misc`, `.misc.date`), `.b-stats_bar` (`.anime`, `.manga`, `.bar .first/.second/.third`, `.stat_names`, `.compatibility`), `.p-profiles-show .lifetime`, `.p-profiles-show .profile-content .activity`, `.bar.vertical`, `.b-user` (`.named_avatar`, `.avatar`, `.detailed`), `.b-club`, `.p-profiles-show .about`, `.b-achievement`, `.b-badge`, `.b-achievements_notifier`
- **Списки пользователя и настройки (Этап 4)**: `.p-user_rates-index .l-menu`, `.mini-charts`, `.stat-categories .category`, `.b-table`, `.order-control`, `.list-lines` (`.selectable`, `.index`, `.name a`, `.rate-text`, `.episodes_total`, `.anons`, `.ongoing`, `.rewatches`, `tr.edit-form form`), `.list-groups .summary.lines`, `.list-posters .user_rate`, `.p-userlist_comparer` (`.exact-same`, `.almost-same`, `.slightly-difr`, `.abslt-difr`), `.p-profiles-edit`
- **Форум, новости и топики (Этап 5)**: `.p-topics header.head h1 a.reload`, `.p-topics .l-menu .b-forums`, `.p-topics .l-menu .block2` (`.clubs`, `.sticky-topics`, `.reviews`, `.calendar`, `.contests`), `.b-forums .forum` (`.link-with-input .link`, `.topics`, `.reload`), `.b-topic`, `.b-topic.b-topic-preview`, `.b-topic.b-topic-minified`, `.p-topics-show .b-topic > .inner`, `.b-status-line`, `.b-footer_vote` / `.b-topic .footer-vote`, `.b-news_wall-topic`, `.b-news_line-topic`, `.p-dashboards-show .cc-news .c-news_topics .b-topic`
- **Комментарии, BB-коды, редактор и диалоги (Этап 5)**: `.b-comments`, `.b-comment`, `.b-topic-preview .b-comment`, `.b-comment-info`, `.b-comment > .inner aside.buttons`, `.aside-expanded.b-comment > .inner aside.buttons`, `.b-replies`, `.b-mention`, `.b-prgrph`, `.b-comments .comments-loader` / `.comments-hider` / `.comments-expander` / `.faye-loader` / `.messages-postloader` / `.comments-collapser`, `.b-comments-notifier`, `.b-height_shortener` (`.shade`, `.expand`), маркеры `body[data-locale] .b-new_marker::before` / `.b-offtopic_marker::before` / `.b-summary_marker::before` / `.b-spoiler_marker::before` / `.b-abuse_marker::before` / `.b-broadcast_marker::before`, `.b-quote`, `.b-quote-v2`, `.b-spoiler`, `.fullwidth > .b-spoiler`, `.b-spoiler_block`, `code.b-code_inline`, `.b-code-v2`, `.b-poll`, `.b-shiki_editor`, `.b-shiki_editor-v2` (`.menubar`, `.menu_group`, `.ProseMirror`, `textarea.ProseMirror`, `.ProseMirror-prompt`, `.unsaved-content`, `.app-placeholder`), `.b-reviews_navigation` (`.navigation-container`, `.navigation-node*`), `.b-review-topic`, `.b-review_opinion_marker`, `.b-review_votes`, `.p-dialogs`, `.p-messages`, `.b-dialog`, `.b-message`, `.b-dialog .to_dialog`, `.p-messages .mass-actions`
- **Мобильная и планшетная версия (Этап 6)**: `.l-top_menu-v2.is-search-mobile`, `.l-page .menu-toggler .toggler`, `.l-page .menu-slide-outer .l-menu`, `.l-page.menu-expanded .l-menu`, `.p-dashboards-show .v2 .mobile-slider-prev` / `.mobile-slider-next`, `.b-comment .item-mobile` / `.item-quote-mobile`, `.b-hot_topics-v2`, `.b-feedback`, `.b-to-top`, `.p-profiles-show .cc-favourites`, `.p-dashboards-show .cc-ongoings`, `.p-user_rates-index .b-options-floated`, `.p-user_rates-index .list-groups`, `.b-subposter-actions` / `.b-subposter-action`, `.l-footer .links`
- **Опциональные аддоны (`css/addons/`)**: `.id-01`, `.id-01_control-block`, `.id-01__slide`, `.id-01__buttons-2`, `.id-01__button` (`slider-grid.css`); `.id-0`, `.id-0_control-block`, `.id-0__slide`, `.id-0__buttons-2`, `.id-0__button` (`mega-slider.css`)

## Принятые решения и причины
1. **Подключение через `@import url()`**: подтверждено пользователем; создан `main.css`, объединяющий модули по этапам.
2. **Отказ от обложки профиля и фонового изображения**: по решению пользователя `body` принудительно очищен от `background-image`, а блоки `.page_background_color`, `.body_background`, `.b-edit_styles .page_border` скрыты.
3. **Единый холст `body` и `.l-page` (`--md-sys-color-surface`)**: убирает устаревший «коробочный» эффект 2010-х с обводкой страницы; визуальная иерархия строится уровнями `surface-container-*` (шапка `surface-container`, выпадающие меню/диалоги/тултипы `surface-container-high`, поля `surface-container-lowest`).
4. **Сохранение нативного иконочного шрифта и высоты шапки Shikimori**: мы не переопределяем `font-family` и `content` на иконочных `::before`, чтобы не ломать встроенные векторные глифы сайта и не зависеть от загрузки внешнего шрифта иконок; сохранение базовой геометрии `.l-top_menu-v2` исключает смещение бейджей и подменю.
5. **State layers на кнопках через `background-image: linear-gradient(...)`**: позволяет накладывать честный полупрозрачный слой MD3 (`8%` / `12%`) поверх любого `background-color` даже на одиночных тегах `<input type="submit">`, где недоступны псевдоэлементы `::before` / `::after`.
6. **Нативный `accent-color: var(--md-sys-color-primary)` для чекбоксов**: браузер автоматически выбирает контрастный цвет галочки как в тёмной (`#D0BCFF` фон → тёмная галочка), так и в светлой (`#6750A4` фон → белая галочка) теме.
7. **Разделение карточек `.b-topic` и `.b-comment` на странице темы и в превью форума**: на `.p-topics-show` контейнер `.b-topic` оборачивает весь блок `.b-comments`, поэтому карточкой оформляется `.p-topics-show .b-topic > .inner`, а на `/forum` комментарии внутри `.b-topic-preview` отделяются тонкими линиями без «карточки в карточке». Также на `.comments-hider` / `.comments-expander` / `.comments-loader` не задаётся `display`, чтобы не ломать нативное скрытие неактивных кнопок.
8. **Комплексный аудит layout / spacing / alignment по всем модулям (`02`–`06`)**:
   - В выпадающем меню шапки (`.l-top_menu-v2 .submenu`) нативная ширина иконки `50px` заменена фиксированной колонкой `24px` + `gap: 12px` и единой левой осью `12px` для `.legend` и пунктов `> a` (включая вложенную ветку `.icon-top` и триггер `.menu-dropdown.profile > span`).
   - В карточках отзывов (`.b-review-topic`, `.b-reviews_navigation .review-controls`) и ограничителе высоты (`.b-height_shortener`) стрелка и текст объединены в единую pill-кнопку `.expand` со стрелкой `↓`, убран отрицательный нативный `margin-top: -15px` у кнопок под отзывами, а шапка отзыва выровнена по flex-осям.
   - В карточках профиля (`.b-stats_bar`, `.lifetime`, `.activity`) выстроен вертикальный ритм `16px / 12px / 8px`, прогресс-бар увеличен до `20px` с центрированными числами, а первый пункт `.stat_names` выровнен по левому краю через `margin-left: -6px`.

## Известные проблемы
- Закрытые разделы, требующие авторизации (редактор `.b-shiki_editor`, диалоги `/dialogs`, личные сообщения `/messages`, настройки `/edit/styles`), оформлены по проверенным селекторам из эталонных стилей E-design и shiki-theme и живых таблиц стилей Shikimori без авторизованной сессии.
- Сервер Shikimori инлайнит только верхнеуровневые `@import url(...)` и не разворачивает вложенные относительные `@import` внутри `main.css`. Поэтому в настройках Shikimori модули `css/01..06` (и при желании `css/addons/*.css`, `css/theme-light.css`) подключаются отдельными строками; в расширении **Stylus** (Firefox) работает одна строка `@import url("https://artonka.github.io/ShikiMD3/main.css");`.

## Публикация и рабочие договорённости (для переноса в новый чат)
- **Рабочий домен Shikimori**: `https://shikimori.io/`.
- **Репозиторий и публикация**: `https://github.com/artonka/ShikiMD3` (ветка `main`), GitHub Pages — `https://artonka.github.io/ShikiMD3/`. Пользователь разрешает коммитить и пушить изменения в репозиторий (`git push origin main`).
- **Проверка в браузере**: настроен MCP-сервер `chrome-devtools` (через Edge) для живой визуальной проверки `shikimori.io` (десктоп и мобильный вьюпорт `390×844`, тёмная и светлая темы).
- **Предпочтения пользователя**:
  - **Не присылать в чат полный текст изменённых CSS-файлов или `progress.md`** — только краткую сводку со ссылками на файлы.
  - Файлы остаются модульными (в отдельных файлах `css/01..06`, `css/theme-light.css`, `css/addons/`).
  - Обложка профиля и фоновая картинка не нужны.

## Следующий шаг
Все 6 этапов и комплексный аудит layout/spacing/alignment завершены и опубликованы. В новом чате достаточно прочитать `progress.md` и продолжать точечные правки или новые аддоны по запросу пользователя.
