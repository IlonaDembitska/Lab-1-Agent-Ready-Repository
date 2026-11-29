# Лабораторна 4 — пакет доказів

- Автор: **Дембіцька Ілона**, група: **4CS-43** · дата подання: 2026-11-29
- Курсовий репозиторій: https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository · SHA подання: останній коміт `main` на момент знімка (докази прибито до `374e802`)
- Форк чужого проєкту: https://github.com/IlonaDembitska/bytes.js · SHA подання: `4a71018` (`master`; зміна — гілка `lab4/change` `18f7236`, відкат — `lab4/rollback-drill` `2fcdea2`) · ліцензія проєкту: MIT — [LICENSE](https://github.com/IlonaDembitska/bytes.js/blob/9ddc13b6c66e0cb293616fba246e05db4b6cef4d/LICENSE)
- Задеплоєний застосунок: https://lab-1-agent-ready-repository.vercel.app (production, відкривається без входу; превʼю-гілки захищені Vercel Authentication)
- Зелений CI на поданому SHA: [Actions → main](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/actions?query=branch%3Amain) (верхні CI і Gates — для останнього коміту `main`)

Усі посилання нижче — permalink на коміт `374e802` (стан доказів) або на коміти форку; на гілки посилань немає.

## 1. Таблиця прийняття

| Критерій | Крок | Доказ (permalink) | Стан |
|---|---|---|---|
| Той самий курсовий репозиторій, теки lab1–lab3 на місці | брама | [docs/ на поданому коміті](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/tree/374e80226904d92167fe319ccf90ef28650e85c8/docs) — `lab1/`, `lab2/`, `lab3/`, `lab4/` | ✅ |
| CI зелений на поданому SHA | брама | [Actions, гілка main](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/actions?query=branch%3Amain) — CI і Gates для останнього коміту main; для доказового коміту `374e802` — CI #132 і Gates #51 (спроба 2) зелені ([прогони гілки](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/actions?query=branch%3Alab4%2Fstep-08)) | ✅ |
| Обидва репозиторії публічні | брама | [курсовий](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository) · [форк](https://github.com/IlonaDembitska/bytes.js) — відкриваються без входу | ✅ |
| Чужий проєкт: не мій код, ліцензія автора на місці | брама | [LICENSE форку, MIT](https://github.com/IlonaDembitska/bytes.js/blob/9ddc13b6c66e0cb293616fba246e05db4b6cef4d/LICENSE) · оригінал — visionmedia/bytes.js, нульова точка `9ddc13b` ([context.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/context.md)) | ✅ |
| Харнес прогнався по чужому коду | брама | агент у форку: [change.md §4–5](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/change.md) (зміна `index.js` в окремому worktree) · читачі кроку 03 по коду форку: [traces/multi-*](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/tree/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/traces) · [autonomy-log, сесії 1 і 3](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/autonomy-log.md) | ✅ |
| Журнал автономності — ≥6 сесій | брама | [autonomy-log.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/autonomy-log.md) — 10 сесій; дати комітів журналу 2026-11-12 … 2026-11-29 ([історія файлу](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/commits/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/autonomy-log.md)) | ✅ |
| Прогони без обходу перевірок дозволів | брама | deny-конфігурації без `--auto`: [opencode.readonly.json](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/opencode.readonly.json), [change.md §4](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/change.md), [scripts/harness/opencode.harness.json](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/scripts/harness/opencode.harness.json) | ✅ |
| Агент не редагував файли тестів | брама | правило `"test/*": "deny"`; після прогону `git status` — лише ` M index.js` ([change.md §4–5](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/change.md)); два характеризаційні твердження оновила я сама | ✅ |
| Секретів і персональних даних немає | брама | [secret-scan.txt](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/secret-scan.txt) (повторено на фінальному стані, розділ 2) · у трасах `recordInputs/recordOutputs: false` ([hardening.md §6](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/hardening.md)) | ✅ |
| Відновлений контекст чужого проєкту | 00 | [context.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/context.md) | ✅ |
| Характеризаційні тести фіксують поточну поведінку | 01 | [characterization.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/characterization.md) · [test/characterization-parse.js у форку](https://github.com/IlonaDembitska/bytes.js/blob/4a710180578a387ff733df4fc4a8d4cc8e6068d3/test/characterization-parse.js) | ✅ |
| Обмежена зміна + виконаний відкат | 02 | [change.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/change.md) · [коміт зміни `18f7236`](https://github.com/IlonaDembitska/bytes.js/commit/18f7236b3c43ec82042a2e282505ae3afabbc977) · [rollback.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/rollback.md) · [коміт відкату `2fcdea2`](https://github.com/IlonaDembitska/bytes.js/commit/2fcdea252af811dcdbc3d715a3d91ddbc64e64a8) | ✅ |
| Мультиагентність із бюджетом + зупинений прогін | 03 | [multiagent.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/multiagent.md) · зупинки: [budget-stop.jsonl](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/traces/budget-stop.jsonl), [multi-q1-multi-maxturns3.json](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/traces/multi-q1-multi-maxturns3.json) | ✅ |
| Памʼять і процедура дослідження з критерієм зупинки | 04 | [memory.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/memory.md) · [research-memory-on.json](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/traces/research-memory-on.json) / [off](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/traces/research-memory-off.json) | ✅ |
| Мультимодальний вхід + мовлення або транскрипція | 05 | [multimodal.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/multimodal.md) · 12 випадків на задеплоєному застосунку: [traces/multimodal-mm-*](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/tree/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/traces) | ✅ |
| Зміцнення деплою + доказ спрацювання ліміту | 06 | [hardening.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/hardening.md) · стеля: [prod-budget.json](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/traces/prod-budget.json) (429), вимикач: [prod-killswitch.json](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/traces/prod-killswitch.json) (503), траса з проду: [prod-traced.json](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/traces/prod-traced.json) | ✅ |
| Аудит вартості одного прогону + екстраполяція ×10 | 07 | [cost.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/cost.md) · сирі записи: [cost-A](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/traces/cost-A-cheap-escalate.jsonl), [cost-B](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/traces/cost-B-strong.jsonl) · [scripts/harness/cost-report.ts](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/scripts/harness/cost-report.ts) | ✅ |
| Взаємна перевірка: обидва боки + підтвердження партнера | 08 | [repro.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/repro.md) · підтвердження партнерки: [issue #1](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/issues/1) · моє в неї: [issue #23](https://github.com/lizka030330/Lab-1-Agent/issues/23) | ✅ |
| Цей звіт: таблиця, посилання, інструменти, як повторити | 09 | цей файл (розділи 1–7) | ✅ |

## 2. Де що лежить

| Доказ | Файл або посилання |
|---|---|
| відновлений контекст, 5 файлів, карта залежностей, зони ризику | [context.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/context.md) |
| характеризаційні тести, покриття, мутаційний прогін | [characterization.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/characterization.md) |
| обмежена зміна, межі агента, перегляд дифа | [change.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/change.md) |
| план і виконання відкату | [rollback.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/rollback.md) |
| мультиагентність, бюджет, порівняння 1 vs розгалуження | [multiagent.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/multiagent.md) · [multi-runs.jsonl](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/multi-runs.jsonl) |
| памʼять харнеса і глибоке дослідження | [memory.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/memory.md) · [memory/](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/tree/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/memory) · [research/](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/tree/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/research) |
| мультимодальність, межі, квота | [multimodal.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/multimodal.md) · [multimodal-results.jsonl](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/multimodal-results.jsonl) |
| зміцнення деплою: телеметрія, вимикач, бюджет, секрети | [hardening.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/hardening.md) · [prod-runs.jsonl](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/prod-runs.jsonl) · [secret-scan.txt](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/secret-scan.txt) |
| аудит вартості, конфігурації A/B | [cost.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/cost.md) · [cost-bank.jsonl](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/cost-bank.jsonl) |
| взаємна перевірка | [repro.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/repro.md) |
| журнал автономності | [autonomy-log.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/autonomy-log.md) |
| траси й сирі записи прогонів | [traces/](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/tree/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/traces) |

**Що лежить у `traces/`:** прогони по чужому коду — `multi-q*-single.json` / `multi-q*-multi.json` (читачі по форку bytes.js); зупинений за бюджетом — `multi-q1-multi-maxturns3.json`, `budget-stop.jsonl`; траса із задеплоєного застосунку — `prod-traced.json`, `prod-normal.json` (з `trace_id` у Langfuse); спрацювання стелі витрат — `prod-budget.json` (429), `prod-killswitch.json` (503), `prod-recovered.json`; аудит вартості — `cost-A-cheap-escalate.jsonl`, `cost-B-strong.jsonl`; памʼять — `research-memory-on/off.json`; мультимодальність — `multimodal-mm-01…12.json`.

## 3. Інструменти й моделі з версіями

| Призначення | Інструмент / модель | Версія | Платно? |
|---|---|---|---|
| агент (кроки 00, 02, харнес Лаб. 3 у CI, аудит вартості) | OpenCode · `opencode/big-pickle`, `opencode/nemotron-3.5-lightning-free` | opencode-ai 1.19.0 | ні (OpenCode Zen free) |
| агенти в коді продукту (читачі/звідник кроку 03, дослідження кроку 04, вхід кроку 05) | Gemini `gemini-3.5-flash-lite` через AI SDK | ai 7.0.165, @ai-sdk/google 4.0.76 | ні (Free tier) |
| верифікатор (інша родина, кроки 03–04) | Ollama `qwen3.5:4b` (локально) | — | ні |
| модель продукту (`/api/agent`) | Gemini `gemini-3.1-flash-lite` | ai 7.0.165 | ні (Free tier) |
| мовлення / транскрипція (крок 05) | `gemini-3.8-flash-tts`, `gemini-3.5-transcribe` | — | ні (Free tier) |
| бекенд трас | Langfuse Cloud (OTLP) | @opentelemetry/sdk-node 0.222.0, @langfuse/otel 5.11.1 | ні (Hobby) |
| деплой, прапорці, лічильники | Vercel Hobby · Global Config · Upstash Redis | Next.js 16.3.4 | ні |
| мова й тести | TypeScript · Vitest · Node | TS 6.0.3 · Vitest 5.0.0 · Node ≥ 22.12 (перевірено на 24.21.0) | — |
| форк | bytes.js · mocha · Stryker | 3.1.2 | — |

Код і тексти писалися в діалозі з Claude (claude.ai, Opus 5.5) поза репозиторієм; запускала, перевіряла й комітила я — це розписано по сесіях у [autonomy-log.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/autonomy-log.md).

## 4. Як повторити мій прогін

Текст нижче партнерка пройшла на кроці 08 ([issue #1](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/issues/1)): перша спроба — на `cb3a69e`, друга — на `563a7a1` після виправлення; усі три докази відтворено, час до першого доказу 5 хв 36 с → 3 хв 49 с.

> **Команди — по одній.** Вставляйте й запускайте кожен рядок окремо (Enter після кожного). Якщо вставити кілька рядків разом, термінал може склеїти їх в один, і `mkdir` впаде з `usage: mkdir [-pv] [-m mode] directory_name ...` — тоді клон піде в поточну теку, а не в нову. Після `cd` перевірте `pwd`: має бути нова тека `~/repro/…`.

Мітка часу для журналу застрягань:
- macOS / Linux: `date +%Y-%m-%dT%H:%M:%S%z`
- Windows PowerShell: `Get-Date -Format o`

- SHA для перевірки: курсовий — коміт подання (`git rev-parse HEAD` на `main`), форк — `4a710180578a387ff733df4fc4a8d4cc8e6068d3`.

### Що потрібно встановити

| Що | Версія, з якою перевірено | Перевірка |
|---|---|---|
| Node.js | 22.12 або новіша (див. `.nvmrc`, `engines` у `package.json`) | `node -v` |
| npm | той, що йде з Node 22 | `npm -v` |
| git | 2.40+ (потрібен `git worktree`) | `git --version` |
| OpenCode CLI — лише для доказу 1 | 1.19.0 | `npm i -g opencode-ai@1.19.0` → `opencode --version` |

Ключі API для доказів 1–3 **не потрібні**: харнес використовує безкоштовні моделі OpenCode Zen, а форк — звичайна бібліотека без мережі. Ключі Langfuse потрібні лише якщо хочете траси; без них харнес працює, `trace_id` буде `null`.

### Перш ніж ставити залежності

`npm ci` / `npm install` виконує скрипти життєвого циклу з `package.json`. Спершу подивіться:
- `package.json` → розділ `scripts` (у курсовому — немає `preinstall`/`postinstall`; у форку — лише `test`, `lint`, `test-ci`, `test-cov`);
- `scripts/harness/opencode.harness.json` — дозволи агента (`bash` за замовчуванням `deny`, дозволено лише `npm test`, `npx vitest`, `npx tsc`, `npm run typecheck`, `npm run lint`, `git status`, `git diff`; `webfetch` — `deny`);
- `.opencode/plugins/` — `guard-env.js` забороняє агенту читати `.env*`, `agent-log.js` пише журнал дій агента в `.agent-log/`.

### Доказ 1 — один прогін харнесу (курсовий репозиторій)

```
D=~/repro/$(date +%Y%m%d-%H%M)-course
mkdir -p "$D"
cd "$D"
pwd
git clone https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository.git .
git checkout <SHA курсового з repro.md>
npm ci
opencode run -m opencode/big-pickle "Відповідай одним словом — ок"
HARNESS_BASE=HEAD npx tsx scripts/harness/run-queue.ts docs/lab3/tasks.jsonl --id t-01
```

- `opencode run …` — перевірка, що модель відповідає. Якщо 90 с тиші — спробуйте `opencode/nemotron-3.5-lightning-free` і передайте її через `HARNESS_MODEL=opencode/nemotron-3.5-lightning-free` у наступній команді.
- `HARNESS_BASE=HEAD` — агент працює від того самого SHA, який ви перевіряєте (без нього база — гілка `main`).
- Харнес створює тимчасове робоче дерево **поруч** із текою клону: `../harness-runs/t-01-<час>` (і прибирає його після прогону) та гілку `harness/t-01-<час>`.
- У Windows PowerShell замість `HARNESS_BASE=HEAD npx …` — `$env:HARNESS_BASE='HEAD'; npx …`.

**Доказ, що вийшло:** у терміналі рядок `pass · … с · ходів … → runs/t-01/<час>`; у теці `runs/t-01/<час>/` — чотири файли: `patch.diff`, `output.txt`, `agent.log`, `run.json`; журнал черги — `runs/queue-<час>.json`. Статус `pass` не обовʼязковий (модель недетермінована) — обовʼязкові артефакт і журнал.

### Доказ 2 — характеризаційні тести на незміненому коді (форк)

```
D=~/repro/$(date +%Y%m%d-%H%M)-fork
mkdir -p "$D"
cd "$D"
pwd
git clone https://github.com/IlonaDembitska/bytes.js.git .
git checkout <SHA форку з repro.md>
npm install
npx mocha --check-leaks test/characterization-parse.js
npm test
```

- У форку немає `package-lock.json` (так в оригінальному проєкті), тому `npm install`, а не `npm ci`; версії devDependencies можуть бути новішими, ніж у автора.
- `index.js` на цьому SHA не змінений відносно оригіналу (`9ddc13b`) — змінювались лише тести й налаштування Stryker.

**Доказ, що вийшло:** `8 passing` для характеризаційних тестів і зелений `npm test` (код виходу 0).

### Доказ 3 — відкат зміни за `docs/lab4/rollback.md` (форк)

Робіть у тій самій теці форку, що й доказ 2 (або в новій — за тими самими командами клонування):

```
git switch -c repro-rollback origin/lab4/change
git log --oneline -3
git revert --no-edit 18f7236
npx mocha --check-leaks test/byte-format.js test/byte-parse.js test/bytes.js test/characterization-parse.js; echo "characterization-exit=$?"
npx mocha --check-leaks test/parse-non-finite.js; echo "new-test-exit=$?"
test -f test/parse-non-finite.js && echo new-test-file=ON-PLACE
```

- `git revert` створює коміт: якщо git просить імʼя — один раз `git config user.name "…"` і `git config user.email "…"` у цій теці.
- `git log` має показати `18f7236 fix: parse() returns null for non-finite numbers …` — саме цей коміт відкочується, **не** коміт тесту `49e17f3`.

**Доказ, що вийшло:** `characterization-exit=0`; новий тест червоний (`new-test-exit` ≠ 0); `new-test-file=ON-PLACE`; у `git log --oneline -3` видно і `fix:`, і `Revert "fix: …"`. Пояснення, чому так, — `docs/lab4/rollback.md` у курсовому репозиторії.

### Як прибрати після себе

```
git worktree prune
git branch --list "harness/*"
git branch -D <гілки harness/…, які створив ваш прогін>
```

## 5. Числа одним місцем

- **Вартість одного прогону** ([cost.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/cost.md)): обрано конфігурацію B — 100 505 токенів на одну пройдену задачу проти 236 648 у A (обидві 8/8). **На ×10 задач** (80): ≈ 8,0 млн токенів і ≈ 31 хв для B; першою в продукті впирається добова квота мовлення (TTS — 10 запитів/добу), для тексту раніше спрацьовує власна стеля кроку 06.
- **Бюджет, що зупинив прогін:** стеля ходів `--max-turns 3` і брейкер квоти (429) — [budget-stop.jsonl](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/traces/budget-stop.jsonl), [multi-q1-multi-maxturns3.json](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/traces/multi-q1-multi-maxturns3.json).
- **Взаємна перевірка:** знайдено припущень у моїй інструкції **1**, виправлено **1** (коміт `563a7a1`) — [repro.md](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/repro.md).
- **Твердження, яке можна перевірити:** якщо в Global Config поставити `dailyLimits.requests = 1`, `/api/agent` без жодного деплою відповідає **429 `budget_exhausted`**, а модель не викликається; `agentEnabled: false` дає **503 `agent_disabled`** ([prod-budget.json](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/traces/prod-budget.json), [prod-killswitch.json](https://github.com/IlonaDembitska/Lab-1-Agent-Ready-Repository/blob/374e80226904d92167fe319ccf90ef28650e85c8/docs/lab4/traces/prod-killswitch.json)).

## 6. Зауваження з передзахисту (заняття 14)

| Зауваження дослівно | Що виправлено | Комміт |
|---|---|---|
| <ЗАПОВНИТИ після передзахисту> | | |

## 7. Чесні обмеження

- **Аудит вартості:** банк звужено до 8 задач Лаб. 3, по одному прогону на конфігурацію — шум між прогонами не виміряно; OpenCode повертає `cache.write: 0`, тож «не було запису в кеш» не відрізнити від «не повідомлено»; у маршруті AI SDK `cacheWriteTokens` не приходить зовсім.
- **Взаємна перевірка:** одна партнерка, обидві на macOS і Node v24.21.0; Windows і машину без Node ніхто не перевіряв.
- **Регресійна брама Лаб. 3 у CI** проганяє кошик regression з k = 1 на безкоштовній моделі, тож буває хибно-червоною: Gates #51 на `374e802`, спроба 1 — `t-04` вперлася в `max_turns` (68,5 с), «РЕГРЕСІЯ (1)»; спроба 2 того ж коміту — зелена. Код задачі t-04 у Лаб. 4 не змінювався.
- **Деплой:** на Hobby у правилі WAF доступна лише дія Log, не Rate Limit; Protection Bypass for Automation не створено (діалог Vercel зависав), тож скрипти на превʼю після ввімкнення захисту не проходять — стелю і вимикач перевірено до цього.
- **Стеля витрат провайдера:** на безкоштовних рівнях грошової стелі немає (і канарки на тарифі теж) — стеля лише власна, рівня застосунку (крок 06).
- Межа функції 300 с не перевірялась навантаженням: найдовша відповідь продукту в прогонах — 6,4 с.
