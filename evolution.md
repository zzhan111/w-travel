# evolution.md — w-travel contract 迭代记录

> 借鉴 `bb-adapter-evolver` 的 `memory/soul.md` 风格。**Append-only**：不删历史、不改历史、只在末尾追加新版本。
> 每段结构：what changed / why / how it round-trips / what v0.x deliberately left for v0.x+1。
>
> **当前生效版本索引**（由最近一次 append 自动维护于文件末尾 §"current-state"；不在此文件中段插入历史，保持 append-only 严格性）

---

## v0.1 → v0.2  (2026-06-19)

### 触发

两个新参考 fixture 落盘到 `q-traveller/`，暴露 v0.1 contract 不能吸收的字段：
- `云南7天-小红书版.xlsx`（v1=小红书版，7 天 6 段城市切换，来源全部小红书）
- `香港3天-小红书版.xlsx`（v1=小红书版，3 天 46 槽/天，每槽带"来源: 小红书 xx 848赞"）

加上 `q-traveller/香港游/Excel版本/` 里 v0=原始 → v2=隐藏景点 → v3=美食 → v4=天气备选 → v5=美食 → v6=交通 → v7=夜生活 → v8=预算优化 这 8 份 mutation 链证明同一 baseline 的多版迭代是常态。

### what changed（v0.2 相比 v0.1 的可验证改动）

| # | 章节 | 改动 | 证据（来自哪个 xlsx 哪个 cell） |
|---|---|---|---|
| 1 | §5 slot 新增 `sources[]` | 槽级 source attribution 是一等公民（不是 string in notes） | 香港 D1 R12 "小红书 wy(869赞) 推荐"、R19 "小红书 wy+晚安小橙(2529赞) 扶梯机位+天桥复古街市" |
| 2 | §5.1 `transport.mode` 扩展 | 加 `高铁 / 拼车 / 景区直通车 / 索道 / 景区电瓶车` | 云南 D2 R06 `动车`、D5 R04 `景区直通车` / `拼车`、D5 R05 `索道`、D5 R07 `电瓶车` |
| 3 | §5.2 `nodeType` 扩展 | 加 `夜生活`；原 `节点` 拆出独立语义 | 香港 D1 R42 "西九龙夜景 0r(免费景点#18) 夜生活"；云南 D7 R09 "购买伴手礼 缓冲" |
| 4 | §5.3 `compressibility` 增加 `可替代` 实际使用 | 原 §5.3 已列但 v0.1 没说语义；v0.2 写明 = "Plan A/B 互备，看天/看时间" | 香港 D1 R38 "中港城3F日落平台 可替代 看日落取决于天气" |
| 5 | §5 slot `notes` 拆出 `costText` / `distanceText` / `safetyNote` | 自由文本可读性差，agent 难 parse | 云南 D2 R05 "约2h，二等座~145元"、香港 D1 R11 "约400米/8分钟"、云南 D6 R10 "海拔3300m！推荐有地暖的客栈" |
| 6 | §11 `provenance` 增 `baselineRef` | variant 维度不进入 v0.2 schema，但 fixture 必须能标注"我是 v1=小红书版，相对 v0=原始" | `q-traveller/香港游/Excel版本/香港3天-原始.xlsx` + 8 份 mutation 同目录 |
| 7 | §13 scale table 增 "迭代链" 行 | 显式承认同一 baseline 的多版是 contract 必须能 round-trip 的形态 | 上述 8 份 mutation |

### what v0.2 deliberately did NOT do

- **不加 `variants[]` 字段**。原因（用户决策 2026-06-19）：v0.2 只对单份 plan 负责，iteration 链由 `q-traveller` 自己用文件系统（`v0=原始` / `v1=小红书` / `v2=隐藏景点`）组织。contract 通过 §11 `provenance.baselineRef` 让 fixture 知道自己属于哪条链，但不把 variants 升格为 schema 一等公民。
- **不升级 §5.1/5.2/5.3 vocabulary 到 FAIL**。v0.2 仍然是 WARN，避免在 round-trip 阶段把老 fixture 拒之门外。
- **不写 `w-plan-eval`**。本次迭代只更新 contract，工具链留给 v0.3。
- **不写 `w-plan-import`**。xlsx → JSON 转换也是 v0.3。
- **不放 8 份 mutation xlsx 进 fixtures/**。v0.2 fixture 只放 2 份标杆（云南 v1=小红书 / 香港 v1=小红书）；mutation 全集按需 round-trip，避免 fixtures 爆炸。

### how to verify

把 `云南7天-小红书版.xlsx` 和 `香港3天-小红书版.xlsx` round-trip 进 v0.2 schema，要求：
1. 每个 Day 行的 `sources[]` 非空
2. 每个"核心体验"槽都有 `safetyNote` 字段
3. 每个 `可替代` 槽都有 `sources[].planB` 引用
4. 扩展后的 `transport.mode` 词汇表覆盖到所有交通槽
5. 扩展后的 `nodeType` 词汇表覆盖到所有槽
6. `provenance.baselineRef` 字段非空，且能指向 v0=原始 fixture（v0.3 写 import 工具时验证）

### open items for v0.3

- [ ] `w-plan-import`（xlsx → contract JSON）
- [ ] `w-plan-eval`（§12 规则 1-7 至少实现 FAIL；8-9 升级为 FAIL）
- [ ] §10 `vendorComms` 与 `bb-adapter-evolver` 的接入位（`vendorComms[].status` 能不能从携程/小红书/马蜂窝抓回来）
- [ ] §11 `provenance` 加 `iterationReason` 字段（v2=隐藏景点 / v3=美食 / v4=天气备选——每个 mutation 的"为什么变"）
- [ ] §15 v0.2 → v0.3 的兼容性测试：v0.1 fixture 在 v0.2 schema 下必须能加载（向后兼容）
- [ ] 8 份 mutation 的 catalog 化（不带进 schema，但 fixtures/ 下放索引文件 `香港3天-迭代索引.md`）

### how agent/AI should use this evolution log

- 任何 v0.2 之后的新改动**只追加到本文件底部**，不在中间插入。
- 新版本号在文件头加一行 `## v0.2 → v0.3 (YYYY-MM-DD)`。
- 每个改动必须能在 `q-traveller/` 里找到 xlsx 证据 cell。
- "deliberately did NOT do" 比 "what changed" 更重要——它显式记录了当时**否决**的方案，避免下次又走回头路。

---

## v0.1 (2026-06-19, frozen)

### 触发

用户在根目录 `/home/zhang/w-travel/` 下从零起 contract，要求支持 10 分钟到 100 天的旅游计划，且明确"参考原 evolver 项目"（即 `bb-adapter-evolver`）的 infra 风格（contracts / skills / methodology / tools / memory 五件套）。

### v0.1 范围

- 顶层 8 字段：schemaVersion / id / title / duration / header / phases / days / slots / budget / risks / lodging / gear / vendorComms / provenance
- `slots[]` 是 single source of truth
- `nodeType` / `compressibility` 拆成两个字段（消歧"硬节点"在两个 xlsx 都出现的歧义）
- 3 个 controlled vocab（transport.mode / nodeType / compressibility）v0.1 全部 WARN，不 FAIL
- `provenance.openItems` append-only agent 记忆栈
- 5 行 scale table（10min / 1day / 9day / 30day / 100day）

### v0.1 标杆 fixture

- `云南行程(1).xlsx`（用户自带，9 天 6 段；怒江大峡谷）
- `香港3天.xlsx`（用户自带，3 天 25-30 槽/天）

### v0.1 已知 gap（v0.2 已部分解决）

- `sources[]` 缺失 → v0.2 解决
- `transport.mode` 缺高铁/索道/拼车/景区直通车 → v0.2 解决
- `nodeType` 缺夜生活/打卡合并 → v0.2 解决
- `compressibility=可替代` 语义未明 → v0.2 写明
- `notes` 自由度过高 → v0.2 拆 `costText/distanceText/safetyNote`
- `provenance` 缺 `baselineRef` → v0.2 解决

### 仓库元数据

- URL: https://github.com/zzhan111/w-travel
- 首 commit: `f17a462` feat(contract): initial travel-plan contract v0.1 + repo skeleton
- 文件: .gitignore / README.md / docs/claude/contracts/travel-plan/v0.1.md / memory/soul.md
- push: gh repo create --public --source=. --push (zzhan111/w-travel)


---

## current-state (auto-maintained, do NOT edit by hand)

> 每次 contract 版本升级时由 agent 追加更新此段。这是 evolution.md 唯一的
> "可重写" 区域（仅限于本段；上面所有版本段不重写）。

| version | date | status | path | first commit |
|---|---|---|---|---|
| v0.1 | 2026-06-19 | frozen | `docs/claude/contracts/travel-plan/v0.1.md` | f17a462 |
| v0.2 | 2026-06-19 | current | `docs/claude/contracts/travel-plan/v0.2.md` | cb1fda9 |

**当前生效 = v0.2**。
**Repository**: https://github.com/zzhan111/w-travel
**GitHub HEAD**: 待本次 commit 完成后由 `git log -1 --oneline` 写入


### post-verify (2026-06-19)

- v0.2 commit: see `git log --oneline -1 origin/main` on main branch (sha was last-known: 04a4a15 at amend time; will diverge on any future change)
- 2 files / 643 insertions
- Backward compat: v0.1 fixture (云南 9-day) remains in repo at `docs/claude/contracts/travel-plan/v0.1.md`
