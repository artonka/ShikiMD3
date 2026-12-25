# Аудит ShikiMD3 (Material Design 3 / Expressive Review)

- **Дата аудита:** 2026-12-25
- **Объект:** текущее состояние рабочей копии ShikiMD3 на диске (`main.css`, `css/01-tokens.css`–`css/06-mobile.css`, `css/theme-light.css`, `css/addons/*`, `progress.md`, поверх незакоммиченных правок после `25c5dde`).
- **Режим:** Review + Modernize (`material-expressive-skill`), доказательная проверка без выдуманных «pass».
- **Источники доказательств:** статический разбор CSS и паритета токенов (87 парных токенов, 0 отсутствующих/неопределённых `var()`), математическая матрица контраста WCAG 2.2 AA (включая state layers и `opacity`), инспекция живых таблиц стилей Shikimori (`application.css`, `vendors-8f7a0944.css`, `shiki.css`), живой DOM/computed-style аудит и визуальная проверка в Edge/Chrome на `shikimori.io` (`1280px`, `1024px`, `959px`, `767px`, `480px`, `390px`, тёмная и светлая темы, масштаб текста `150%`/`200%`).
- **Итог ревью:** **Needs changes** — базовая иерархия поверхностей MD3, паритет токенов и тёмная тема на публичных экранах выстроены чисто, однако зафиксированы конкретные `P0`-дефекты контраста, специфичности и перекрытий.

---

## 1. Проблемы `P0` (сломанная вёрстка, нечитаемый контраст, перекрытия)

### [x] P0-1. Светлая тема: падение контраста акцентного текста ниже WCAG AA (`4.5:1`) на повышенных поверхностях под state layers и `opacity` — *исправлено (батч 1, 2026-12-25)*
- **Файлы / строки / селекторы:**
  - `css/theme-light.css:11-30, 33-41, 61-85, 96-120` (`--md-sys-color-primary` `#6750A4`, `secondary` `#625B71`, `tertiary` `#7D5260`, `error` `#B3261E`, `--shiki-status-*`, `--md-state-*-focus`/`-pressed` `12%`)
  - `css/04-profile-lists.css:755-785` (`.p-user_rates-index .stat-categories .category:focus-visible`)
  - `css/05-forum-comments.css:1448-1479` (`.b-spoiler_block > span:focus-visible`, `:active`)
  - `css/05-forum-comments.css:2189-2218` (`.b-reviews_navigation .navigation-node .count` с `opacity: 0.82`)
  - `css/02-base-header-controls.css:868-876` (`.l-top_menu-v2 .submenu > a:hover::before`, `:focus-visible`)
- **Причина (расчётная матрица WCAG 2.2 AA):** при наложении state layer `12%` (focus/pressed) на светлые контейнеры `surface-container` (`#F3EDF7`), `surface-container-high` (`#ECE6F0`) и `surface-container-highest` (`#E6E0E9`) итоговый контраст падает ниже `4.5:1`:
  - `.stat-categories .category:focus-visible`: `#6750A4` на `#ECE6F0 + 12% on-surface` = **4.16:1**;
  - `.b-spoiler_block > span:focus-visible` / `:active`: `#6750A4` на `#ECE6F0 + 12% primary` = **4.48:1**;
  - `.b-reviews_navigation .navigation-node .count` (`opacity: 0.82`) при `:active` (`12%` pressed на `surface-container-low`): **4.41:1**;
  - `--md-sys-color-primary` на `surface-container-highest` + `8%` on-surface hover = **4.26:1**, + `12%` focus/pressed = **3.94:1**, + `12%` primary focus/pressed = **4.25:1**;
  - `--md-sys-color-primary` на `surface-container` + `12%` on-surface focus/pressed = **4.42:1**; аналогичная просадка (до **3.93–4.48:1**) у `secondary`, `tertiary`, `error` и всех 6 `--shiki-status-*`.
- **Исправление (2026-12-25):** в `css/theme-light.css` углублены светлые акценты/статусы/маркеры (`#5B4593`, `#575064`, `#6F4855`, `#A2221B`, `#005691`, `#345D21`, `#6C4E0A`, `#005E5E`), в `css/01-tokens.css` синхронизирован `--md-sys-color-inverse-primary`, в обоих файлах `focus`/`pressed` state layers переведены на `0.10`, в `css/02-base-header-controls.css` добавлен `.l-top_menu-v2 .submenu > a:focus-visible::before`. Расчётная матрица WCAG 2.2 AA: 0 провалов (минимум **4.81:1** на `surface-container-highest + 10%`, `.count` с `opacity: 0.82` — **4.54:1**; живой браузерный прогон ещё не выполнялся).

### [x] P0-2. Недокрашенные вертикальные графики активности `.bar.vertical` (нечитаемый текст в обеих темах + нативная ось) — *исправлено (батч 2, 2026-12-25)*
- **Файлы / строки / селекторы:**
  - `css/04-profile-lists.css:420-455` (`.bar.vertical`, `.activity .bar.vertical`, `.bar.vertical .y_label`, `.bar.vertical .line .bar-container .value`, `.activity .bar.vertical .line .bar:hover .value`)
- **Причина (подтверждено в `application.css` и на живом `/Kadonnut`):** отсутствуют переопределения для 3 нативных правил:
  - `.bar.vertical .y_label` остаётся `rgb(68, 68, 68)` (`#444444`) → в тёмной теме на `#1D1B20` контраст **1.89:1** (нечитаемо);
  - `.bar.vertical .line .bar-container .value` остаётся `white` → в светлой теме на `#EADDFF` (`--md-sys-color-primary-container`) контраст **1.24:1** (нечитаемо);
  - `.bar.vertical` сохраняет нативный `border-bottom: 1px solid #999999` (зафиксировано в live DOM на `/Kadonnut` на десктопе и мобильном `390px`).
- **Исправление (2026-12-25):** заданы `border-bottom-color: var(--md-sys-color-outline-variant)` для `.bar.vertical`, `color: var(--md-sys-color-on-surface-variant)` для `.y_label`, `color: var(--md-sys-color-on-primary-container)` для `.value` и `color: var(--md-sys-color-on-primary)` на `.bar:hover .value`. Проверено по computed styles в тёмной и светлой темах на `/Kadonnut` (`.bar:hover .value` проверено по коду и матрице контраста).

### [x] P0-3. Плейсхолдеры редактора и пагинации перебиваются нативным `#999999` из-за специфичности — *исправлено (батч 1, 2026-12-25)*
- **Файлы / строки / селекторы:**
  - `css/02-base-header-controls.css:2131-2139` (`textarea::placeholder`, `input::placeholder`)
  - `css/05-forum-comments.css:1819-1859` (`.b-shiki_editor .body .editor textarea`, `.b-shiki_editor .links .link-value`)
  - `css/05-forum-comments.css:2140-2150` (`.b-shiki_editor-v2 .app-placeholder .textarea`)
- **Причина (подтверждено в `application.css`):** нативные селекторы `.b-shiki_editor .body .editor textarea::-webkit-input-placeholder`, `.b-shiki_editor .body .editor .prose-mirror::-webkit-input-placeholder`, `.b-shiki_editor .links .link-value::-webkit-input-placeholder`, `.b-shiki_editor-v2 .app-placeholder .textarea::-webkit-input-placeholder` и `.p-animes_collection-index .pagination .no-hover input::-webkit-input-placeholder` (и `mangas`/`recommendations`/`comparer`) имеют специфичность `(0,3,1)`–`(0,3,2)` и перебивают наши правила `(0,0,2)`–`(0,1,2)`. Итог `#999999` в светлой теме на `#E6E0E9` (редактор) даёт **2.16:1**, на `#FFFFFF` (инпуты) — **2.85:1**.
- **Исправление (2026-12-25):** в `css/02-base-header-controls.css` добавлены высокоспецифичные селекторы редактора и пагинации для `::placeholder` и отдельным блоком для `::-webkit-input-placeholder` (безопасно для Firefox; проверено статически, живой браузерный прогон ещё не выполнялся).

### [x] P0-4. Утечка специфичности и сломанное неактивное состояние `.off` у маркеров комментариев (`.*_marker.off::before`) — *исправлено (батч 3, 2026-12-25)*
- **Файлы / строки / селекторы:**
  - `css/05-forum-comments.css:1118-1198` (`body[data-locale] .b-new_marker.off::before`, `.b-offtopic_marker.off::before`, `.b-summary_marker.off::before`, `.b-spoiler_marker.off::before`, `.b-abuse_marker.off::before`, `.b-broadcast_marker.off::before` + `:focus-visible`)
- **Причина (подтверждено в `application.css`):**
  - `body[data-locale="ru"] .b-new_marker.off::before` и `body[data-locale="ru"] .b-summary_marker.off::before` (и `en`) имеют специфичность `(0,3,2)` и перебивают наши `(0,2,2)` → остаётся нативный `#7b8084` на прозрачном фоне (**3.97:1** в светлой теме на `#F7F2FA`, провал WCAG AA);
  - для `.b-abuse_marker.off::before` и `.b-broadcast_marker.off::before` состояние `.off` не выделено, поэтому неактивный тоггл красится как активный (`error-container` / `tertiary-container`) вместо спокойного `surface-container-high` / `on-surface-variant`.
- **Исправление (2026-12-25):** выделен общий блок `.off::before` со специфичностью `(0,3,2)` для всех 6 маркеров (`surface-container-high` / `on-surface-variant` / `outline-variant`) + `:focus-visible`, а состояния `.off:hover::before` / `.off:active::before` (`(0,4,2)`) подсвечивают тоггл семантическим акцентом. Проверено по computed styles в тёмной (`8.37:1`) и светлой (`7.69:1`) темах под `body[data-locale="ru"]`.

### [x] P0-5. Тёмные иконки внешних сайтов (`.b-external_link`) сливаются с тёмным фоном — *исправлено (батч 2, 2026-12-25)*
- **Файлы / строки / селекторы:**
  - `css/03-catalog-title.css:1688-1710` (`.b-external_link.wikipedia`/`.official_site`/`.world_art`/`.kage_project` для `.linkeable::before`, `.none::before`, `a::before`, `span::before`)
- **Причина (подтверждено визуально на `/animes/52991-sousou-no-frieren`):** чёрная иконка `W` у `Википедия` / `Wikipedia` и тёмные иконки (`World Art`, `Kage Project`) почти не видны на `#141218`. Токен `--shiki-invert-dark-icon` применён к `twitter`/`x` и `pika-*`, но отсутствует для тёмных иконок `.b-external_link`.
- **Исправление (2026-12-25):** для монохромных тёмных иконок (`wikipedia`, `official_site`) применён `filter: var(--shiki-invert-dark-icon)`, для тёмных логотипов (`world_art`, `kage_project`) — светлая подложка `background-color: var(--shiki-studio-logo-bg)` с `border-radius: var(--md-sys-shape-corner-extra-small)` (в светлой теме прозрачно). Проверено по computed styles в тёмной и светлой темах на `/animes/52991-sousou-no-frieren`.

### [x] P0-6. Переполнение числа за границы короткого бара `.bar.horizontal` (критический риск невидимого текста в светлой теме) — *исправлено (батч 2, 2026-12-25)*
- **Файлы / строки / селекторы:**
  - `css/03-catalog-title.css:1734-1794` (`.bar.horizontal .line .bar-container .bar`, `:has(.value:not(:empty))`, `.value`)
- **Причина (подтверждено визуально на `/animes/52991-sousou-no-frieren`):** у короткой полосы `30270` («Запланировано» в «В списках у людей») текст `.value` выходит справа за край цветного бара на фон карточки. В светлой теме у `.bar.s0` (`color: #FFFFFF`) число, вылезшее на `#F7F2FA`, становится невидимым (**1.12:1**).
- **Исправление (2026-12-25):** горизонтальный `padding` перенесён с `.bar` на `.value`, добавлены `max-width: 100%; overflow: hidden;` на `.bar`, `min-width: fit-content;` на `.bar:has(.value:not(:empty))` и `white-space: nowrap;` на `.value`. Проверено в тёмной и светлой темах на `/animes/52991-sousou-no-frieren`: `overflowPx: 0` (включая «Запланировано» `30270`).

### [x] P0-7. Нативная светлая верхняя рамка `#eeeeee` в итогах списков `.summary.lines.library` — *исправлено (батч 2, 2026-12-25)*
- **Файлы / строки / селекторы:**
  - `css/04-profile-lists.css:965-979` (`.p-user_rates-index .list-groups .summary.lines`/`.posters` + `.list`/`.library`)
- **Причина (подтверждено в `application.css` и на живом `/Kadonnut/list/anime`):** нативное правило `.p-user_rates-index .list-groups .summary.lines.library` (`border-top: 1px solid #eeeeee`) имеет специфичность `(0,4,0)` и перебивает наше `.p-user_rates-index .list-groups .summary.lines` `(0,3,0)`.
- **Исправление (2026-12-25):** добавлены селекторы `(0,4,0)` для `.summary.lines.list`/`.library` и `.summary.posters.list`/`.library`. Проверено по computed styles в тёмной и светлой темах на `/Kadonnut/list/anime`: `borderTopColor === borderRightColor` (`--md-sys-color-outline-variant`).

### [x] P0-8. Мобильный ярлык выдвижного меню `.menu-toggler .toggler` перекрывает `.subheadline` — *исправлено (батч 3, 2026-12-25)*
- **Файлы / строки / селекторы:**
  - `css/06-mobile.css:91-115, 240-243` (`.l-page:has(.menu-toggler)` для `header.head`, `.headline`, `.midheadline`, `.subheadline`, `.b-topic > .subheadline`, `.l-content > .subheadline`, `.p-user_rates-index:has(.menu-toggler) .list-groups .subheadline`, `.p-user_rates-index .b-options-floated`)
- **Причина (подтверждено визуально на мобильном топике `390×844` и замерами на `/Kadonnut/list/anime` при `959px`):** `padding-right: 36px` защищает только `header.head` и `.p-user_rates-index .b-options-floated`; на `<=1023px` фиксированный ярлык `< меню` физически перекрывает правый край `.subheadline` («Комментарии» и заголовки списков).
- **Исправление (2026-12-25):** добавлен `padding-right: 40px` на заголовки/вкладки и `margin-right: 38px` на `.b-topic > .subheadline`, `.l-content > .subheadline` и `.p-user_rates-index:has(.menu-toggler) .list-groups .subheadline` (с обнулением внутри `.l-menu`). Проверено замерами в живом DOM: на топике `390×844` `subh.right: 343.5 < toggler.left: 359.4` (`overlap: false`), на `/Kadonnut/list/anime` при `959×844` `subh.right: 908 < toggler.left: 919.2` (`clearOfToggler: true`).

### [x] P0-9. Критически узкая зона нажатия кнопки мобильного поиска на планшетах (`768–1023px` / `767px`) — *исправлено (батч 3, 2026-12-25)*
- **Файлы / строки / селекторы:**
  - `css/06-mobile.css:16-25` (`@media screen and (max-width: 1023px)` — `.l-top_menu-v2 .menu-icon.search`, `.l-top_menu-v2 > a.menu-icon.search.mobile`)
- **Причина (подтверждено живым замером на `/animes/52991-sousou-no-frieren` при `767×844`, `mq1023: true`):** `.menu-icon.search.mobile` имеет размер **20×46px** — ниже даже десктопного минимума WCAG 2.5.8 (`24×24px`) и меньше мобильного стандарта (`44px`).
- **Исправление (2026-12-25):** заданы `flex-shrink: 0; min-width: 44px; min-height: 44px; padding: 0 var(--md-space-2); text-align: center; box-sizing: border-box;` без переопределения `display`. Проверено замерами на `767×844` (`/animes/52991-*`), `390×844` (топик и тайтл) и `959×844` (списки): `44×46px` (на `959px` — `49.7×46px`).

---

## 2. Проблемы `P1` (неконсистентность токенов/отступов/состояний, недокрашенные блоки, адаптив)

### [x] P1-1. Нативный синий `:hover`/`:active` на `.moderation a.link` на десктопе (`>767px`) — *исправлено (батч 3, 2026-12-25)*
- **Файлы / строки / селекторы:** `css/05-forum-comments.css:2841-2896` (`.b-ban`/`.b-log_entry`/`.b-user_rate_log .moderation a.link`), `css/06-mobile.css:407-447`
- **Причина (`application.css`):** в `05` стилизован только `a:not(.link)`, а `a.link` переопределён только на `<=767px`. На десктопе при `:hover`/`:active` пробивается нативный синий фон `rgb(29, 120, 183)` / `rgb(21, 87, 133)`.
- **Исправление (2026-12-25):** в `css/05-forum-comments.css` добавлены базовые и интерактивные состояния (`:hover` / `:focus-visible` / `:active` / `[disabled]`) для `.moderation a.link` через токены MD3; в `css/06-mobile.css` мобильные кнопки дополнены `:focus-visible` и `min-height: 44px`. Проверено статически по каскаду против `application.css` (визуально в авторизованной модерации не проверялось).

### [x] P1-2. Нативная тёмная пунктирная черта `#333333` под номером текущей страницы пагинации — *исправлено (батч 4, 2026-12-25)*
- **Файлы / строки / селекторы:** `css/02-base-header-controls.css:2967-2974` (`.p-animes_collection-index`/`.p-mangas_collection-index`/`.p-recommendations-index`/`.p-userlist_comparer-show .pagination .no-hover .link-current:not(.active)`)
- **Причина (подтверждено на живом `/animes` и в `application.css`):** сохраняется `border-bottom: 1px dotted #333333` (**1.47:1** в тёмной теме).
- **Исправление (2026-12-25):** заданы `border-bottom: 1px dotted var(--md-sys-color-outline); color: var(--md-sys-color-on-surface);` со специфичностью `(0,5,0)`. Проверено по computed styles против `application.css` на синтетическом узле (тёмная и светлая темы).

### [x] P1-3. Нативный цвет `.score_marker_star` (`steelblue` `#4682b4`) вне `.collection_score` — *исправлено (батч 2, 2026-12-25)*
- **Файлы / строки / селекторы:** `css/03-catalog-title.css:77-83` (`.score_marker_star`, `.collection_score .score_marker_star`)
- **Причина (`application.css`):** базовый `.score_marker_star` остаётся `rgb(70, 130, 180)` (**3.49–3.66:1** в светлой теме и **4.15:1** в тёмной).
- **Исправление (2026-12-25):** задан `.score_marker_star { color: var(--md-sys-color-primary); }` (сохранён `--shiki-on-poster-scrim` внутри `.collection_score`). Проверено в тёмной и светлой темах на `/animes/52991-sousou-no-frieren`.

### [x] P1-4. Обрезка текста при масштабировании шрифта `150%–200%` (WCAG 1.4.4 Resize Text) — *исправлено (батч 2, 2026-12-25)*
- **Файлы / строки / селекторы:**
  - `css/03-catalog-title.css:510-531` (`.p-dashboards-show .v2 .db-update .tags`, `.b-tag`, `.b-anime_status_tag`)
  - `css/03-catalog-title.css:1677-1686`, `css/04-profile-lists.css:106-114, 753-762` (сайдбарные `.subheadline`)
- **Причина (живой тест на `/` и `/animes/52991-sousou-no-frieren`):** на `150%`/`200%` текст тегов в `.db-update .tags` режется по вертикали (`sh: 23 > ch: 18`, 5–7 блоков с обрезкой), а заголовки сайдбара «В списках у людей» / «На других сайтах» режутся по горизонтали (`sw: 253 > cw: 215`) из-за нативного `white-space: nowrap; overflow: hidden;`.
- **Исправление (2026-12-25):** для `.db-update .tags` и вложенных тегов сняты жёсткие `height`/`overflow: hidden` (`height: auto; overflow: visible; line-height: 1.35`), для сайдбарных `.subheadline` заданы `white-space: normal; overflow: visible; overflow-wrap: break-word;`. Проверено в живом DOM при `100%`/`150%`/`200%`: 0 обрезанных тегов из 34 на `/` и 0 обрезанных заголовков сайдбара на `/animes/52991-sousou-no-frieren`.

### [x] P1-5. Зоны нажатия ниже целевых норм на мобильных (`<44px`) и отдельных десктопных контролах (`<24px`) — *исправлено (десктоп — батч 2; мобильные — батч 3, 2026-12-25)*
- **Файлы / строки / селекторы:**
  - `css/06-mobile.css:145-190, 344-530, 745-755` (`min-height: 44px` / `min-width: 44px` на кнопках, `.b-subposter-action`, `.navigation-node`, `.item-mobile`, `.item-quote-mobile.is-active`, `.profile-actions > a`, `.b-options-floated a`, `.b-height_shortener .expand`, `.b-list_switchers .switcher`, `.c-score-preset`, `.pagination .link`, `.subheadline-buttons .b-link_button.mini`, `.b-show_more`, `.b-add_to_list .trigger-arrow`, `.c-filter-select`, `.c-ms-control`, `.b-footer_vote .vote-group .vote`) — *исправлено*
  - `css/02-base-header-controls.css:435-452` (`.b-options-floated a` — `min-height: 24px`) — *исправлено*
  - `css/03-catalog-title.css:369-413` (`.b-tag` — `min-height: 24px`) — *исправлено*
- **Проверка:**
  - **Mobile (`390×844` на `/animes/52991-*` и топике):** `.menu-icon.search.mobile` (`44×46px`), `.item-mobile` (`44×46.4px`), `.b-add_to_list .trigger` (`44px`) и `.trigger-arrow` (`44×44px`), `.b-subposter-action` (`44×44px`), `.b-reviews_navigation .navigation-node` (`44×44px`), `.b-options-floated a` (`44px`), `.b-height_shortener .expand` (`44px`). Остальные мобильные контролы (`.b-list_switchers`, `.c-score-preset`, `.pagination .link`, `.subheadline-buttons`, `.c-filter-select`, `.c-ms-control`, `.b-show_more`) проверены статически по коду.
  - **Desktop (`1280px`):** `.b-options-floated a` и `.b-tag` = `24px` (высота `.headline` сохранена `36px`).

### [x] P1-6. Полоса «Темы дня» (`.b-hot_topics-v2`) на десктопе молча обрезает правые пункты — *исправлено (батч 4, 2026-12-25)*
- **Файлы / строки / селекторы:** `css/02-base-header-controls.css:1597-1640` (`.b-hot_topics-v2`, `.b-hot_topics-v2:not(.red-alert)::after`, `::-webkit-scrollbar*`)
- **Причина (живой замер и визуал на `/` `1280px`):** `scrollWidth: 1323 > clientWidth: 1168`, при этом `flex-wrap: nowrap; overflow-x: auto; scrollbar-width: none;` скрывает ~155px последних тем без скроллбара и без градиентной подсказки прокрутки.
- **Исправление (2026-12-25):** возвращён тонкий горизонтальный скроллбар (`scrollbar-width: thin; height: 4px`) и добавлен sticky-градиент прокрутки справа на `.b-hot_topics-v2:not(.red-alert)::after` с запасом `padding-right: var(--md-space-6)` (не затрагивает `.red-alert` и рамку). Проверено в живом DOM на `/` (`1280px`).

### [x] P1-7. Нарушения микро-осей выравнивания — *исправлено (сайдбары — батч 2; `#` — батч 3; оболочка — батч 4, 2026-12-25)*
- **Файлы / строки / селекторы:**
  - `css/02-base-header-controls.css:415-448` (`.headline:has(> .misc-links)` + `.misc-links`) — *исправлено*: единая flex-ось `align-items: center; gap: var(--md-space-2); padding-left: 0;` (проверено на `/` `1280px`: `headline` `36px`, `mlCenterDiff: 0px`);
  - `css/03-catalog-title.css:1677-1686`, `css/04-profile-lists.css:106-114`, `css/04-profile-lists.css:753-762` (`.b-animes-menu .block .subheadline`, `.c-history .subheadline`, `.p-user_rates-index .l-menu .block .subheadline`) — *исправлено*: `padding: 2px 0` (проверено на `/animes/52991-sousou-no-frieren`, `/Kadonnut`, `/Kadonnut/list/anime`);
  - `css/02-base-header-controls.css:729-746` (`.l-top_menu-v2 .menu-dropdown.main > span.submenu-triangle`, `> span > span`, `.submenu-triangle::after`) — *исправлено*: сняты фиксированные `width: 190px` и `margin-right: 25px` (`width: auto; min-width: 0; margin-right: var(--md-space-1);`; проверено на `/`: ширина `132.9px` вместо `190px`, `marginRight: 4px`);
  - `css/05-forum-comments.css:708-714`, `css/06-mobile.css:113-118` (`.b-comment header .hash`, `a.hash`) — *исправлено*: `margin-top: 0; vertical-align: baseline; line-height: inherit;` (проверено на топике `390×844`: `marginTop: 0px`).

### [x] P1-8. `@font-face` для `Roboto` Bold (`700`) загружает файл Medium (`500`) — *исправлено (батч 4, 2026-12-25)*
- **Файлы / строки / селекторы:** `css/01-tokens.css:51-76`
- **Причина (проверено по коду):** в правилах `font-weight: 700` указаны URL `KFOlCnqEu92Fr1MmEU9fABc4EsA.woff2` и `KFOlCnqEu92Fr1MmEU9fBBc4.woff2` — точные дубли `font-weight: 500` (строки 37 и 47). Без локально установленного Roboto жирный текст (`700`) рендерится как `500`.
- **Исправление (2026-12-25):** заменены на официальные woff2-ресурсы `Roboto` `700` (`fonts.gstatic.com/s/roboto/v51/...`, кириллица и латиница) и убран fallback `local("Roboto Medium")`. Оба URL проверены запросом `HEAD` (HTTP `200`).

### [x] P1-9. Неполные интерактивные состояния в WYSIWYG-редакторе ProseMirror — *исправлено (батч 3, 2026-12-25)*
- **Файлы / строки / селекторы:** `css/05-forum-comments.css:2112-2191` (`.ProseMirror-menu-dropdown-item`, `.ProseMirror-menuitem`, `.ProseMirror-prompt-close`)
- **Причина (`vendors-8f7a0944.css`):** не заданы `:hover`/`:focus-visible` для `.ProseMirror-prompt-close` и `:focus-visible`/`:active` для `.ProseMirror-menu-dropdown-item` / `.ProseMirror-menuitem`.
- **Исправление (2026-12-25):** добавлены полные `:hover` / `:focus-visible` / `:active` состояния через state layers и токены MD3 для `.ProseMirror-menu-dropdown-item`, `.ProseMirror-menuitem` и `.ProseMirror-prompt-close` (и попутно нормализован `padding` инпутов `.ProseMirror-prompt` на `var(--md-space-3)`). Проверено статически по коду/каскаду (живой редактор требует авторизации).

### [x] P1-10. Аддоны слайдеров: мелкие индикаторы и низкий контраст активной точки в светлой теме — *исправлено (батч 4, 2026-12-25)*
- **Файлы / строки / селекторы:** `css/addons/slider-grid.css:67-111` (`.id-01__buttons-2`, `.id-01__button`), `css/addons/mega-slider.css:65-109` (`.id-0__buttons-2`, `.id-0__button`)
- **Причина (проверено по коду):** точки `7×7px` и `8×8px` меньше целевой зоны нажатия; `.active` использует `var(--md-sys-color-primary)`, который в светлой теме тёмный (`#6750A4`) и теряется на тёмном градиенте/арте.
- **Исправление (2026-12-25):** кликабельная зона точек увеличена до `24×24px` (`36×24px` / `40×24px` для активной капсулы) через `padding: 8px; background-clip: content-box;` при сохранении визуальной точки `8×8px`, на панель индикаторов добавлен нижний тёмный градиент-скрим, а `.active` и `:focus-visible` переведены на `var(--shiki-on-poster-scrim, #F5EFF7)` (высокий контраст в обеих темах). Проверено статически и на синтетическом узле в DOM (живой блок «Обо мне» с аддонами не проверялся).

---

## 3. Проблемы `P2` (мелкая полировка, чистота MD3)

1. **[x] `P2-1` — Рассинхрон `--md-topbar-height` (`56px` vs реальные `46px`):** *исправлено (2026-12-25)* в `css/01-tokens.css:329` (`--md-topbar-height: 46px;`), синхронизировано с реальной высотой шапки Shikimori и мобильным `max-height` `.submenu` в `css/06-mobile.css:332`.
2. **[~] `P2-2` — ~30 «сырых» некратных 4px значений `padding`/`gap` вместо `--md-space-*`:** *частично закрыто попутно в батчах 2–3* (`.b-options-floated a`, `.b-tag`, `.db-update .tags`, `.ProseMirror-prompt`); *массовая замена оставшихся оптических отступов (`6px 14px`, `6px 18px`, `8px 14px`, `10px 8px`, `0 3px`) осознанно пропущена*, чтобы не менять плотность таблиц/форм/кнопок и не вносить риск переносов в закрытых и непроверенных зонах.
3. **[x] `P2-3` — State layers `focus`/`pressed` (`12%` → `10%`) и дубль кривой motion:** *исправлено* (`focus`/`pressed` переведены на `0.10` в батче 1; `--md-sys-motion-easing-emphasized` обновлён на `cubic-bezier(0.05, 0.7, 0.1, 1)` в `css/01-tokens.css:333`, 2026-12-25).
4. **[~] `P2-4` — Аудит `!important` и `overflow: hidden`:** *`overflow: hidden` / `:focus-visible` исправлено (2026-12-25)* — добавлен внутренний `outline-offset: -2px` на `.b-achievement a:focus-visible` (`css/04-profile-lists.css:609-611`) и `.b-news_wall-topic > a[href]:focus-visible` (`css/05-forum-comments.css:523-526`), чтобы фокус-кольцо не обрезалось. *Удаление `!important` в `.b-shiki_editor-v2` и `.b-reviews_navigation` осознанно пропущено*: живой редактор не проверен в авторизованной сессии, снятие `!important` несёт риск регрессий против нативных стилей.
5. **[x] `P2-5` — Плотность `← назад` рядом с заголовком страницы в списках:** *исправлено (2026-12-25)* в `css/02-base-header-controls.css:332-341` — добавлены `padding: var(--md-space-1) var(--md-space-2); margin-right: var(--md-space-2);` на `header.head h1 a.back, header.head h2 a.back` (проверено в живом DOM на `/Kadonnut/list/anime`: `h1` без переноса `71.6px`, `a.back` `94.2×30px`).

---

## 4. Честный статус проверки по зонам

| Зона | Тёмная (Desktop `1280px`) | Светлая (Desktop `1280px`) | Mobile (`390` / `480` / `767` / `959` / `1024px`) |
|---|---|---|---|
| **1. Оболочка** (`.l-top_menu-v2`, `.submenu`, `.global-search`, `.l-footer`, `.b-to-top`, `.b-feedback`) | `проверено визуально + по коду/computed` *(модалки, тултипы, `.tipsy`, `#toast-container` — только `по коду`)* | `проверено визуально + по коду/computed` *(модалки, тултипы, `.tipsy`, `#toast-container` — только `по коду`)* | `проверено визуально + по коду/computed` *(390, 767, 1024px)* |
| **2. Главная** (`/`, онгоинги, новости, `.b-hot_topics-v2`, `.devise`, `.f-tags`, `.db-update`) | `проверено визуально + по коду/computed` *(+ тест масштаба `150%`/`200%`)* | `проверено визуально + по коду/computed` | `проверено по коду/computed` *(390, 1024px; без скриншота)* |
| **3. Каталог** (`/animes`, `.c-ms-*`, пагинация, `.b-catalog_entry`) | `проверено по коду/computed` *(вкл. открытый `.c-ms-dropdown` и `.c-ms-chip`)* | `проверено по коду/computed` | `проверено по коду/computed` *(390px)* |
| **4. Тайтл / персонаж / человек / франшиза / календарь** (`/animes/52991-*`, `/characters/186854-*`, `/people/23829-*`, `/franchise`, `/ongoings`) | `проверено визуально + по коду/computed` *(тайтл + отзывы визуально; все 6 статусов `.b-add_to_list`, `150%`/`200%`)* | `проверено по коду/computed` *(без визуального скриншота тайтла)* | `проверено по коду/computed` *(390, 480, 767px)* |
| **5. Профиль, достижения, турниры** (`/Kadonnut`, `/Kadonnut/achievements`, `/contests`) | `проверено визуально + по коду/computed` *(профиль визуально; аддоны `css/addons/*` и «Обо мне» — только `по коду`)* | `проверено по коду/computed` *(аддоны — только `по коду`)* | `проверено по коду/computed` *(390px на `/Kadonnut`)* |
| **6. Списки и сравнение** (`/Kadonnut/list/anime` lines + posters) | `проверено визуально + по коду/computed` *(posters визуально; lines computed; inline-edit и `.p-userlist_comparer` — `не проверено визуально`)* | `проверено по коду/computed` *(inline-edit и comparer — только `по коду`)* | `проверено по коду/computed` *(390, 959px; inline-edit и comparer — `не проверено`)* |
| **7. Форум, комментарии, BB-коды, редактор** (`/forum`, 2 топика) | `проверено по коду/computed` *(опросы `.b-poll`, блоки кода `.b-code-v2`, живой редактор — только `по коду`)* | `проверено по коду/computed` | `проверено визуально + по коду/computed` *(390px топик визуально; редактор — `не проверено`)* |
| **8. Личка, настройки, авторизованные формы** (`/users/sign_in`, `/dialogs`, `/messages`, `/edit/*`) | `/users/sign_in` — `проверено по коду/computed`; `/dialogs`, `/messages`, `/edit/*`, `CodeMirror`, inline-формы — **`не проверено визуально`** | то же | **`не проверено`** |

---

## 5. Список непроверенного (нужна ручная проверка / авторизованная сессия)

1. **Авторизованные разделы (Зона 8):** `/dialogs`, `/messages` (массовые действия, вложенные сообщения, `.b-dialog`), `/edit/*` (вкладки настроек, чекбоксы уведомлений `/edit/notifications`, `CodeMirror` в `/edit/styles`, `.vue-tags-input`, формы смены пароля/ника, `.b-dangerous-actions`).
2. **Интерактивный редактор и модерация (Зона 7):** живой `.b-shiki_editor` и WYSIWYG `.b-shiki_editor-v2` / `ProseMirror` (всплывающие диалоги, тулбар, мобильные кнопки `.mobile_placeholder`, предпросмотр, `.unsaved-content`), а также `.b-poll`, `.b-code-v2` / `.hljs`, `.b-ban`, `.b-log_entry`, `.b-user_rate_log`.
3. **Авторизованные сценарии списков и сравнения (Зона 6):** inline-форма редактирования строки `tr.edit-form form`, страница сравнения `.p-userlist_comparer`, реальная работа 6 статусов `.b-add_to_list` с сохранением и сменой состояния.
4. **Динамические оверлеи (Зона 1):** живые `.b-modal`, `.tooltip-inner` / `.b-catalog_entry-tooltip` (наведение на карточку), `.tipsy`, `#toast-container`, `.b-tip`, `Pikaday` (`.pika-single`), `noUiSlider` (`.noUi-*`).
5. **Профильный контент (Зона 5):** блок «Обо мне» с живыми аддонами `css/addons/slider-grid.css` (`.id-01`) и `css/addons/mega-slider.css` (`.id-0`), а также `.b-achievements_notifier` и `.b-stats_bar .compatibility`.
6. **Визуальные скриншоты светлой темы** на Каталоге, Тайтле, Профиле, Списках и Форуме (выполнялась проверка по коду/computed, скриншот снят для Главной).

---

## 6. План батчей правок (Шаг 2)

- [x] **Батч 1 (P0) — Токены, светлая тема и зона 1 (глобальная оболочка):** `css/01-tokens.css`, `css/theme-light.css`, `css/02-base-header-controls.css` (`P0-1`, `P0-3`, а также переход state layers `focus`/`pressed` на `0.10` из `P2-3`). *(выполнено 2026-12-25; проверено расчётной матрицей WCAG 2.2 AA и статическими проверками)*
- [x] **Батч 2 — Тайтл, каталог, профиль и списки (`P0` + `P1`):** `css/03-catalog-title.css`, `css/04-profile-lists.css` (+ 1 точечная правка `min-height: 24px` в `css/02-base-header-controls.css` для `P1-5` десктоп) (`P0-2`, `P0-5`, `P0-6`, `P0-7`, `P1-3`, `P1-4`, `P1-5` десктоп, `P1-7` сайдбары + попутная нормализация `padding` из `P2-2`). *(выполнено 2026-12-25; проверено в живом DOM/computed в тёмной и светлой темах на `/`, `/animes/52991-sousou-no-frieren`, `/Kadonnut`, `/Kadonnut/list/anime`, включая масштаб `150%`/`200%`)*
- [x] **Батч 3 — Форум, маркеры, модерация, ProseMirror и мобильная версия (`P0` + `P1`):** `css/05-forum-comments.css`, `css/06-mobile.css` (`P0-4`, `P0-8`, `P0-9`, `P1-1`, `P1-5` мобильные `44px`, `P1-7` `#`, `P1-9`). *(выполнено 2026-12-25; все 9 `P0` из аудита закрыты; `P0-4`, `P0-8`, `P0-9`, `P1-5` и `P1-7` `#` проверены в живом DOM/computed в тёмной и светлой темах на `390px`/`767px`/`959px`; `P1-1` и `P1-9` проверены статически по каскаду)*
- [x] **Батч 4 (`P1` — остаток батча 1 + аддоны слайдеров):** `css/01-tokens.css`, `css/02-base-header-controls.css`, `css/addons/slider-grid.css`, `css/addons/mega-slider.css` (`P1-2`, `P1-6`, `P1-7` оболочка, `P1-8`, `P1-10`). *(выполнено 2026-12-25; все `9/9 P0` и `10/10 P1` закрыты; проверено в живом DOM на `/` + HTTP `200` для woff2 + статический контроль всех CSS)*
- [x] **Безопасная `P2`-полировка (`P2-1`, `P2-3`, `P2-4` `:focus-visible`, `P2-5`):** `css/01-tokens.css`, `css/02-base-header-controls.css`, `css/04-profile-lists.css`, `css/05-forum-comments.css`. *(выполнено 2026-12-25; массовая замена оптических отступов `P2-2` и снятие `!important` из `P2-4` осознанно пропущены во избежание регрессий в закрытых и неавторизованных экранах)*
