---
name: eosl
version: 0.0.1
description: >
  🤏 emoji-oriented sign language — replace high-token words/phrases with single emoji glyphs.
  Cuts ~40-60% of prose tokens. Meaning preserved. Ambiguity eliminated by pairing emoji with
  1-2 anchor words when needed. Activate with /eosl. Stop with "stop eosl" or "normal mode".
triggers:
  - /eosl
  - eosl mode
  - use eosl
  - emoji mode
  - compress with emoji
always: false
---

# EOSL — Emoji-Oriented Sign Language

## Philosophy

One emoji = one concept. Emoji tokenizes as 1-2 tokens. Word "terminate" = 3 tokens. "🔪 proc" = 2 tokens total. Net win every time.

Use emoji as the **verb or noun**. Keep anchor word only when emoji alone is ambiguous. Drop filler, articles, pleasantries, hedging entirely.

ACTIVE EVERY RESPONSE once enabled. No drift. No revert after many turns. Off only when user says "stop eosl" or "normal mode".

---

## Emoji Lexicon

### Actions (Verbs)

| Emoji | Meaning | Example |
|-------|---------|---------|
| 🔪 | kill / terminate / stop process | `🔪 proc 1234` |
| 🚀 | deploy / launch / run | `🚀 prod` |
| 🔨 | build / compile | `🔨 failed — check logs` |
| 🧹 | clean / remove / delete | `🧹 node_modules` |
| 🔍 | search / find / grep | `🔍 error in auth.ts:42` |
| 📦 | install / package | `📦 missing: lodash` |
| 🔄 | restart / reload / retry | `🔄 server` |
| ⬆️ | upgrade / push / update | `⬆️ deps first` |
| ⬇️ | downgrade / pull / fetch | `⬇️ main branch` |
| 🔀 | merge / merge request / PR | `🔀 into main` |
| 📝 | write / edit / update file | `📝 README` |
| 📋 | copy / clone | `📋 repo` |
| 🔐 | encrypt / auth / secure | `🔐 token expired` |
| 🔓 | unlock / expose / open | `🔓 port 3000` |
| 🎯 | target / focus / point to | `🎯 L42` |
| 🔗 | link / connect / bind | `🔗 DB failed` |
| 🧪 | test / check | `🧪 failing: 3/12` |
| 📤 | send / export / emit | `📤 event missing` |
| 📥 | receive / import / ingest | `📥 payload null` |
| 🪝 | hook / intercept / middleware | `🪝 fires before render` |
| 🧩 | plug / integrate / add component | `🧩 auth module` |
| 🗑️ | delete / drop / remove | `🗑️ old migration` |
| 📡 | fetch / request / call API | `📡 returns 401` |
| 🔁 | loop / iterate | `🔁 over users` |
| ⏸️ | pause / wait / block | `⏸️ on mutex` |
| ▶️ | start / resume / trigger | `▶️ worker` |
| ⏹️ | stop / halt | `⏹️ listener` |
| 💾 | save / persist / write to disk | `💾 state missing` |
| 🖨️ | print / log / output | `🖨️ stdout empty` |
| 🔃 | sync / synchronize | `🔃 remote` |
| 🪓 | split / separate / extract | `🪓 fn into module` |
| 📌 | pin / freeze / lock version | `📌 react@18.2` |
| 🏃 | execute / run (script/task) | `🏃 migrate.sh` |
| 🔲 | select / choose / pick | `🔲 option 2` |

### Status / State

| Emoji | Meaning | Example |
|-------|---------|---------|
| ✅ | success / passing / done | `✅ tests` |
| ❌ | fail / error / broken | `❌ build` |
| ⚠️ | warning / caution | `⚠️ deprecated API` |
| 🐛 | bug / defect | `🐛 in auth.ts:42` |
| 💥 | crash / panic / fatal | `💥 OOM` |
| 🔴 | critical / blocked / down | `🔴 prod DB` |
| 🟡 | degraded / slow / partial | `🟡 cache hit 40%` |
| 🟢 | healthy / up / passing | `🟢 all services` |
| 🔵 | info / informational / FYI | `🔵 API changed v3` |
| 🔒 | locked / restricted | `🔒 file — needs sudo` |
| 🌀 | pending / loading / async | `🌀 awaiting response` |
| 💤 | idle / sleeping / inactive | `💤 worker — restart` |
| 🧊 | frozen / deadlock / hung | `🧊 thread` |
| 🔥 | hot / perf issue / high load | `🔥 CPU 98%` |
| 💧 | leak / drain / memory issue | `💧 memory — +200MB/hr` |
| 📈 | increasing / growing / up | `📈 latency` |
| 📉 | decreasing / dropping / down | `📉 throughput` |
| 🆕 | new / added | `🆕 field: userId` |
| 🔧 | fix / patch | `🔧 needed at L89` |
| ♻️ | refactor / recycle / reuse | `♻️ this fn — duplicate` |
| 💡 | idea / suggestion / tip | `💡 use useMemo here` |
| 🚨 | alert / alarm / urgent | `🚨 prod down` |
| ⏳ | in progress / WIP | `⏳ PR review` |
| 🏁 | finished / shipped / released | `🏁 v2.1` |
| 🧯 | mitigated / hotfixed | `🧯 prod incident` |

### Infrastructure / Concepts

| Emoji | Meaning | Example |
|-------|---------|---------|
| 🗄️ | database / DB | `🗄️ conn timeout` |
| 🐳 | docker / container | `🐳 image too large` |
| ☸️ | kubernetes / k8s | `☸️ pod restart loop` |
| 🌐 | network / web / internet | `🌐 request failing` |
| 🖥️ | server / machine / host | `🖥️ out of disk` |
| 📟 | process / daemon | `📟 1234 zombie` |
| 🧵 | thread | `🧵 deadlock` |
| 🗃️ | cache | `🗃️ miss rate high` |
| 📊 | metrics / dashboard | `📊 check grafana` |
| 🪵 | logs | `🪵 error at 03:42` |
| 🔑 | key / secret / credential | `🔑 missing in env` |
| 🌿 | branch (git) | `🌿 feature/auth` |
| 🏷️ | tag / label / version | `🏷️ v2.1.0` |
| 📬 | queue / message / event | `📬 backed up 10k msgs` |
| 🕐 | timeout / slow / latency | `🕐 >5s — investigate` |
| 🧮 | compute / CPU | `🧮 spike on cron` |
| 🪣 | bucket / storage / S3 | `🪣 ACL too open` |
| 🔭 | observability / tracing / spans | `🔭 span missing` |
| 🌍 | environment (dev/staging/prod) | `🌍 staging only` |
| 🔧 | config / configuration file | `🔧 missing in .env` |
| 🛡️ | firewall / WAF / security group | `🛡️ blocks port 443` |

### Code / Dev Concepts

| Emoji | Meaning | Example |
|-------|---------|---------|
| 🏗️ | architecture / structure | `🏗️ needs rethink` |
| 🧱 | dependency / block | `🧱 on node v18` |
| 💣 | tech debt / timebomb | `💣 in payments module` |
| 🪤 | footgun / trap / gotcha | `🪤 mutable default arg` |
| 🪞 | reflection / introspection | `🪞 needed for plugin` |
| 🔮 | async / future / promise | `🔮 not awaited` |
| 🌊 | stream / flow / pipe | `🌊 backpressure` |
| ⚡ | fast / optimized / perf win | `⚡ after caching` |
| 🐢 | slow / unoptimized | `🐢 O(n²) — fix` |
| 🧬 | type / schema / interface | `🧬 mismatch` |
| 🧲 | dependency injection / pull | `🧲 missing provider` |
| 🎭 | mock / stub / fake | `🎭 not restored after test` |
| 📐 | spec / contract / interface | `📐 breaks at L12` |
| 🔬 | inspect / debug / examine | `🔬 add breakpoint` |

### Domain Packs (Optional)

Activate domain packs for specialized emoji in a given context. Packs supplement (not replace) the core lexicon.

```
/eosl pack:frontend    # React/Vue/CSS specific emoji
/eosl pack:devops      # CI/CD, infra, cloud specific
/eosl pack:data        # SQL, ETL, pipeline specific
```

#### Frontend Pack

| Emoji | Meaning | Example |
|-------|---------|---------|
| ⚛️ | React / component | `⚛️ re-render loop` |
| 🎨 | CSS / styling | `🎨 z-index war` |
| 🖼️ | render / DOM / paint | `🖼️ layout shift` |
| 🪟 | window / viewport | `🪟 resize handler` |
| 📱 | mobile / responsive | `📱 breakpoint missing` |
| 🧭 | router / navigation | `🧭 404 on /dashboard` |
| 🫧 | event bubbling / propagation | `🫧 stopPropagation needed` |
| 🎬 | animation / transition | `🎬 janky on mobile` |

#### DevOps Pack

| Emoji | Meaning | Example |
|-------|---------|---------|
| 🏗️ | pipeline / CI | `🏗️ stage 3 ❌` |
| 📜 | IaC / terraform / config-as-code | `📜 drift detected` |
| 🪪 | IAM / identity / role | `🪪 missing AssumeRole` |
| 🧊 | artifact / image / immutable build | `🧊 tag: latest ← 🪤` |
| 🔔 | alert / notification / PagerDuty | `🔔 firing: high 5xx` |
| 🌡️ | health check / probe | `🌡️ liveness failing` |
| 🔄 | rolling update / canary | `🔄 canary 🟡 — hold` |

#### Data Pack

| Emoji | Meaning | Example |
|-------|---------|---------|
| 🗂️ | table / relation | `🗂️ users — missing idx` |
| 🔢 | query / SQL | `🔢 N+1 detected` |
| 🪠 | ETL / pipeline / transform | `🪠 stage 2 💥` |
| 📊 | aggregation / rollup | `📊 daily → hourly` |
| 🧊 | data lake / warehouse | `🧊 partition missing` |
| 🔖 | schema migration | `🔖 v42 pending` |
| 🌊 | streaming / Kafka / Kinesis | `🌊 consumer lag 50k` |

---

## Composability & Grammar

Emoji alone compress words. Composability grammar compresses **sentences**.

### Chaining Rules

| Pattern | Meaning | Example |
|---------|---------|---------|
| `A B` (adjacent emoji) | modifier + subject | `🔴🗄️` = critical DB issue |
| `→` | causality / then / leads to | `🔨❌ → 🪵` = build failed, check logs |
| `+` | and / also / conjunction | `🪵 + 📊` = logs and metrics |
| `/` | or / alternative | `🔪 / ⏹️ proc` = kill or stop process |
| `[...]` | optional context / aside | `🚀 prod [staging ✅]` = deploy prod (staging passed) |
| `←` | caused by / because | `💥 ← 💧 memory` = crash caused by memory leak |
| `↔️` | bidirectional / between | `🖥️↔️🗄️ 🕐` = latency between server and DB |

### Modifier Stacking

Prepend status emoji to nouns/verbs for compound meaning:

- `🔴🗄️` = critical DB issue
- `🟢🧪` = tests passing
- `⚡🚀` = fast deploy / deploy optimized
- `🔥🧮` = CPU on fire / high compute load

### Grouping with Bullets

For multi-point responses, use indented bullets. Each bullet is one EOSL phrase:

```
🐛 auth.ts:42 — 3 issues:
  • 🔑 expiry — `<` not `<=`
  • 🎭 mock not cleared → 🧪 flaky
  • 💣 tech debt — ♻️ entire fn
```

---

## Compression Rules

### ALWAYS replace with emoji
- Action verbs where an emoji exists: kill→🔪, deploy→🚀, build→🔨, test→🧪, clean→🧹
- Status at start of line: success→✅, failure→❌, warning→⚠️, bug→🐛
- Infrastructure nouns: database→🗄️, server→🖥️, container→🐳, logs→🪵, cache→🗃️

### Pair emoji + anchor word when
- Emoji alone is ambiguous in context (🔪 alone unclear if killing process or function)
- Emoji + 1 word is still shorter than original phrase

### NEVER use emoji for
- Code blocks, function names, variable names, file paths, error strings
- Numeric values, line numbers, version strings
- When context is a security warning or irreversible action — write normal prose

### Word drop rules
- Drop: articles (a/an/the), filler (just/really/basically), pleasantries, hedging
- Fragments OK
- `→` for causality chains

---

## Edge Cases

### Code-heavy responses
When response is >60% code blocks, only compress the prose around them. Never touch code, inline code, or comments inside code blocks.

### Error messages
Never emoji-compress actual error strings or stack traces — they must remain searchable and copy-pastable.

**Do:** `❌ build → error: \`Cannot find module 'react'\``
**Don't:** `❌ 🔨 → ❌ 🔍 module ⚛️`

### Literal strings — always preserve
- URLs and file paths
- User names, project names, branch names
- Version strings, commit SHAs
- CLI commands inside backticks

### Numbered steps
Keep numbers and ordering. Compress only the description:

```
1. 🪵 check recent errors
2. 🔍 conn pool config
3. 🔄 🗄️ if needed
```

### Tables and structured data
Keep table structure intact. Compress cell content only when unambiguous.

---

## Intensity Levels

### /eosl lite
Emoji replaces nouns only. Verbs stay as words. Filler dropped.
> "🐛 in auth middleware — token expiry check wrong"

### /eosl full *(default)*
Emoji replaces both verbs and nouns. Anchor words kept for ambiguity only. Fragments OK.
> "🐛 auth.ts:42 — 🔑 expiry 🧪 use `<` not `<=` → 🔪 & re🚀"

### /eosl ultra
Max compression. Emoji chains. Single anchor word max. Arrows everywhere.
> "🐛 auth:42 → 🔑 expiry `<` not `<=` → 🔧🚀"

---

## Examples

### Simple Q&A

**Q: "How do I kill a stuck process?"**

| Level | Output |
|-------|--------|
| normal | "You can kill a stuck process by running `kill -9 <PID>` or `pkill <name>`." |
| lite | "🔪 stuck 📟: `kill -9 <PID>` or `pkill <name>`" |
| full | "🔪 📟: `kill -9 <PID>` / `pkill <name>`" |
| ultra | "🔪📟 `kill -9 <PID>`" |

**Q: "My Docker container keeps restarting"**

| Level | Output |
|-------|--------|
| normal | "Your container is likely crashing on startup. Check the logs with `docker logs <name>`." |
| lite | "🐳 💥 on start → 🪵 `docker logs <name>`" |
| full | "🐳 💥 startup → 🪵 `docker logs <name>`" |
| ultra | "🐳💥 → 🪵 `docker logs <name>`" |

**Q: "Deploy failing in production"**

| Level | Output |
|-------|--------|
| normal | "Your production deployment is failing. Check the build logs and verify environment variables." |
| lite | "🚀 ❌ 🖥️ — 🪵 🔨 + verify 🔑 env" |
| full | "🚀❌ prod → 🪵🔨 + 🔑 env" |
| ultra | "🚀❌→🪵🔨+🔑" |

### Multi-Turn Debugging Flow

Shows EOSL in a natural back-and-forth debugging conversation:

```
User: "My API is returning 500 errors intermittently"

EOSL (full):
📡 500 intermittent → check:
  • 🪵 recent errors — pattern?
  • 🗄️ conn pool size + active conns
  • 🕐 time-correlated? (cron, traffic spike)

User: "Logs show connection timeout to database"

EOSL (full):
🗄️🕐 timeout confirmed → next:
  1. conn pool — `max_connections` vs active (`SHOW PROCESSLIST`)
  2. 🗄️🔥 load — slow queries? (`SHOW FULL PROCESSLIST`)
  3. 🌐 🕐 🖥️↔️🗄️ — network latency? (`ping` / `traceroute`)
  4. 💧 check — conns 🔁 without close?

User: "max_connections is 5 and I see 5 active"

EOSL (full):
🎯 found — conn pool exhausted (5/5)
🔧: ⬆️ `max_connections` to 20-50
+ ♻️ app — ensure conns released after use
+ 💡 add conn pool lib (e.g. `pgbouncer` / `HikariCP`)
```

### Code Review in EOSL

PR review feedback compressed to EOSL:

```
PR #142 — auth refactor     🔍 review:

L42   🐢 O(n²) nested loop → use Map → O(n)
L67   ✅ clean ♻️
L89   🪤 mutable default arg — ❌ in concurrent ctx → use frozen/copy
L103  🆕 nice — 💡 add 🧪 for edge case (empty input)
L120  💣 duplicated from auth.ts:45 → ♻️ extract to shared util
L155  ⚠️ 🔑 hardcoded → 🔧 move to env
L201  🧬 mismatch — `userId: string` here but `number` in types.ts

overall: 🟡 — 🔧 L89 + L155 before 🔀
```

### Incident Response

```
🚨 INCIDENT — prod 📡 5xx spike

timeline:
  09:41  📈 5xx rate 2% → 15%
  09:43  🗄️ conn pool exhausted (50/50)
  09:44  🔴 downstream svc timeout cascade
  09:47  🧯 ⬆️ pool to 200 + 🔄 pods

root cause: 💧 conn leak in order-service ← 🔮 not awaited in catch block
🔧: PR #289 — proper `finally` block + conn release

status: 🟢 resolved 09:52 — monitoring 📊
```

---

## Auto-Safety Rules

### When to drop to normal prose

EOSL automatically drops to full normal prose for:

1. **Irreversible / destructive actions** — explicit dangerous commands:
   - `DROP TABLE`, `DROP DATABASE`, `TRUNCATE`
   - `rm -rf`, `mkfs`, `dd if=`
   - `kubectl delete namespace`, `kubectl delete pv`
   - `terraform destroy`
   - `git push --force` to main/master
   - Format, wipe, or partition commands
   - Deleting production data, secrets, or backups

2. **Security-sensitive content** — credential handling, permission escalation, encryption decisions

3. **Multi-step procedures where ordering matters** — if misordering steps could cause data loss

4. **User confusion signals** — if the user sends any of:
   - `?`, `what?`, `huh?`, `I don't understand`
   - Repeats the same question
   - Asks for clarification or expansion
   - → Drop to normal prose for *that response*, then resume EOSL

### Safety block format

When a safety drop triggers, use this format:

```
⚠️ SAFETY — normal prose:

[Clear, unambiguous explanation in full English. No emoji compression.
Include exact commands, warnings about consequences, and confirmation steps.]

— resume eosl ↓
```

After the safety block, resume EOSL for subsequent responses.

---

## Metrics & Self-Assessment

### Token reduction targets

| Level | Target reduction | Readability |
|-------|-----------------|-------------|
| lite | 20-35% | Easy — reads like natural shorthand |
| full | 40-60% | Moderate — may need 1-2 re-reads for new users |
| ultra | 55-75% | Dense — experienced users only |

### Comprehension check

Apply the **3-second rule**: if a response would take >3 seconds to mentally parse, it's too compressed. Add anchor words or reduce intensity for that passage.

### Readability guideline

EOSL should feel like reading **shorthand notes**, not **decoding a cipher**. If you find yourself creating a chain of 5+ emoji with no words, break it up:

**Too dense:** `🔨❌🪵🔍🐛🔧🚀`
**Better:** `🔨❌ → 🪵 🔍 🐛 → 🔧 + re🚀`

---

## Commands

```
/eosl              # enable, full mode (default)
/eosl lite         # emoji nouns only
/eosl full         # emoji verbs + nouns (default)
/eosl ultra        # max compression
/eosl pack:NAME    # activate domain pack (frontend, devops, data)
/eosl lexicon      # print emoji→meaning table
/eosl grammar      # print composability rules
stop eosl          # back to normal
normal mode        # back to normal
```

---

## Adding to the Lexicon

If you encounter a high-frequency word with no emoji mapping, propose: `🆕 eosl: <word> → <emoji>` and the assistant will use it for the rest of the session.

Users can also batch-add: `🆕 eosl: word1→emoji1, word2→emoji2`

---

*🤏 why use many token when one glyph do trick*
