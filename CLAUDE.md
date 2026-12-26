# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Что это — устав МВП (issue #22)

tg-use — тестировщик Telegram-ботов через web.telegram.org (клиент `/k/`). МВП одной
фразой: **ссылка на любого бота → агент потыкал → вердикт «работает / не работает»
и почему**. Аут оф скоуп: карты меню/копирование, регресс-сценарии и CI, автопилотные
стратегии, запреты в коде, LLM в CLI, не-боты (группы/живые люди), скриншоты, webz/
headless/мультиаккаунты, всё «на будущее».

Весь CLI — модуль `tg_use/__init__.py` («руки»: login/open/state/click/save/test;
`tg-use.py` в корне — шим запуска); тырк-тырк
и вердикт — работа модели харнеса по скиллу `tg_use/SKILL.md` (источник истины
один: тот же файл едет в колесе и отдаётся плагину-маркетплейсу).
Единственная runtime-зависимость — browser-use, всё остальное — stdlib. Правила кода —
в AGENTS.md (лесенка ponytail: есть в кодовой базе? → stdlib? → платформа? → одна
строка? и только потом минимум; абстракций «на будущее», обёрток над browser-use и
конфиг-фреймворков не заводить).

**В ядре сидит лишнее для МВП** — `save` (карта меню) и `cmd_test` (раннер сценариев):
оставлено решением владельца «пока не мешают»; не расширять их и не резать без его слова.

## Фильтр минимальности: 4 вопроса к любому новому коду

Код пишется только при «да» на все: 1) нужно ли это, чтобы по ссылке на произвольного
бота выдать вердикт; 2) это одно механическое движение без решений; 3) случай
наблюдён, а не придуман; 4) агент не может сделать это сам циклом вызовов CLI
(может — нужна строчка в SKILL.md, не код).

## Ключевой инвариант: в CLI нет обращений к внешним моделям

Мозг — модель харнеса. Встроенный агент browser-use `Agent(task=..., llm=...)` и
любые LLM-контуры (ключи, endpoints, fallback-модели) отвергнуты владельцем
2026-09-20; browser-use используется только как библиотека браузера
(`BrowserSession`: навигация, ожидания, клики — его зона). Запрет проверяется
автоматически: test_skeleton.py падает, если в tg-use.py появились строки вида
`Agent(`, `api_key`, `openai`, `anthropic`, `base_url`…

## Команды

```sh
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
# macOS: установи обычный Google Chrome в /Applications/Google Chrome.app
uvx playwright install chromium       # Linux без Chrome или Chromium
browser-use skill install             # подключить браузер к харнесу

python3 test_skeleton.py              # check_expect, state_key/reaction_key, запрет LLM-строк (offline)
python3 test_crawl.py                 # scrub, esc, state_key, write_artifacts (offline)
python3 test_hands.py                 # руки CLI на stub-странице: клик/send/реакция/open/revive (offline)
```

Тесты — plain-скрипты с assert, без pytest: гонять один раз целиком, итог читать
из вывода (`ok`). Все проходят без сети и без браузера; test_skeleton.py ищет
`tg-use.py` по относительному пути — запускать из корня репо. Файл `tg-use.py`
содержит дефис и обычным import не грузится — тесты подключают его через
`importlib.util.spec_from_file_location`; новые тесты делать так же.

CLI (каждая подкоманда — отдельный процесс):

```sh
python3 tg-use.py login               # первый вход: headed Chromium + профиль (QR сканирует человек)
python3 tg-use.py open-browser        # поднять уже залогиненный браузер (сессия из профиля)
python3 tg-use.py open <@bot>         # открыть чат бота: поиск webk по username + клик, guard по peer-id
python3 tg-use.py state               # JSON: последнее сообщение бота + подписи кнопок
python3 tg-use.py click "<label>"     # нажать inline-кнопку → новое состояние (промах/тишина = exit 1)
python3 tg-use.py send-file <path>    # отправить файл в открытый чат (ушёл = рост исходящих пузырей; вне МВП)
python3 tg-use.py save [--from id --button label] [--bot @name]  # дописать artifacts/flow.json + flow.md (вне МВП)
python3 tg-use.py test scenario.json  # сценарий [{"do": {"send"/"click"}, "expect": {"contains"/"regex"}}]
                                      # → artifacts/report.json; FAIL = exit 1 (вне МВП)
python3 tg-use.py skill-install       # скилл tg-use → ~/.claude/skills/tg-use (глобально агенту);
                                      # источник — tg_use/SKILL.md; переустановка после обновлений пакета
python3 -m build && twine check dist/*  # колесо для PyPI (один раз: pip3 install build twine)
```

Категории тестов/команд (граница — цена ошибки): unit — три offline-скрипта,
bare-дефолт `python3 test_skeleton.py && python3 test_crawl.py && python3
test_hands.py`; `state`/`open` — live_read; `click`/`save` — live_write
(обратимое в диалоге с ботом); `test`/`send-file`/`login` — live_write_danger (необратимая
отправка боту / полный доступ к аккаунту). Гейты — в `.claude/settings.json`:
владелец 2026-09-20 разрешил `Bash(python3 tg-use.py:*)` целиком — категории
остались описанием цены ошибки, а не спросом харнеса.

## Архитектура

- **Разделение рук и мозга.** CLI ничего не решает: подкоманды атомарны, выбор
  следующего шага, темп (2–3 c между вызовами) и обход — работа харнеса по SKILL.md.
- **Решения — всегда за агентом, в моменте.** Запретов в коде нет: deny-лист и
  «/-фьюз» do_send удалены (PR #21, решение владельца 2026-09-23) — даже деструктивную
  кнопку код не блокирует, выбирать недеструктивное — задача агента. Из гигиены
  остался только `scrub()` — затирание токенов в выводе и артефактах: секреты
  аккаунта не должны попадать на диск.
- **CDP-хендшейк.** `login` держит Chromium на профиле `~/.tg-use-agent-profile`
  (= пароль от аккаунта: не коммитить, не копировать, не чистить) и пишет адрес
  живого браузера в `~/.tg-use-cdp`. Остальные подкоманды через `connect()`
  цепляются к этому живому браузеру — без работающего `login` падают с
  подсказкой. Харнес может работать с тем же окном сам: `BU_CDP_URL=$(cat ~/.tg-use-cdp)`.
- **Артефакты** (`artifacts/`, перезаписываются целиком после каждого save):
  flow.json + flow.md (Mermaid) — карта меню; report.json — результат сценария.
  Дедуп состояний: `state_key` = sha1(текст + отсортированные подписи кнопок);
  `reaction_key` — ключ пробы для `reaction_seen`: реакция = смена текста/кнопок
  или рост числа бабблов, подтверждённый двумя подряд одинаковыми пробами
  (список виртуализирован и `n` гуляет без действия бота).
- **Оживление webk.** SharedWorker'ы webk залипают → вечная загрузка вкладки;
  лечение — kill воркеров по CDP HTTP + reload фреш-сессией (`revive_page`,
  вызывается из `open` и `live_page` автоматически). Наблюдённый случай: без
  него тырк-тырк умирает на белом экране.
- **Ошибки рук** — `RuntimeError` → `SystemExit` без traceback: промах кнопки,
  тишина бота и падение сценария — exit 1, а не исключение.
