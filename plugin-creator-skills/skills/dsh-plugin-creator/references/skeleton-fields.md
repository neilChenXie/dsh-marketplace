# 6 个骨架文件的逐字段说明

本文是**初始化模式**的明细：复制 `assets/bundle-template/` 后，按本文把每个占位值换成目标项目自己的，同时不破坏 DSH 的加载契约。骨架已就位后的发版改动见 `update-and-check.md`。

> `assets/bundle-template/` 里的 6 个文件**故意保留尖括号占位**（`<包名>` 等），它们是原件，不是待修的产物；要改的是复制出去的那一份。

## 0 占位值清单（交付前必须清零）

| 占位 | 出现在 | 换成 |
|---|---|---|
| `<包名>` | `package.json` 的 `name`、`cordis.patch.yml` 的注释与 `id`/`name`、`lib/index.js` 的模块注释与 `export const name`、`locale/*.json` 的简介 | 新包名（小写 kebab-case，三处同值） |
| `<提供方名>` | `lib/index.js` 的 `DEFAULT_PROVIDER_NAME`、`cordis.patch.yml` 的注释 | 新的提供方名 |
| `<作者>` | `package.json` 的 `author` | 新作者 |
| `<仓库地址>` | `cordis.patch.yml` 注释里的 `pnpm add` 地址 | 本仓库真实 https 地址 |

`四航院`（中文文案）与 `中国交建`（`icon.svg` 的 `aria-label`）属本单位既有口径，模板里保留；换单位或换包专属图标时再替换。

清零检查：

```powershell
rg -n "<包名>|<提供方名>|<作者>|<仓库地址>" .
```

## 1 `package.json` —— npm 清单 + 组合包声明

安装器与市场只读**仓库根**这一份，`name` / `version` 同时是安装目标和版本来源。

| 字段 | 是否要改 | 作用 | 改错/不改的后果 |
|---|---|---|---|
| `name` | **必改** | npm 包名 = 安装目标名 = `cordis.patch.yml` 要加载的模块名 | 与 patch 的 `name` 不一致 → 插件找不到、技能全无；与其他组合包重名 → 互相覆盖。小写 kebab-case；用 `@scope/name` 时 patch 里也要写全 |
| `version` | **必改**（首次）+ 每次发版 | **精确** SemVer，市场靠它判断「有新版本」 | 写成 `^1.0.0` / `~1.0` → 索引校验报错；同一版本重复发布 → 被拦 |
| `description` | **必改** | 包自述，出现在日志/工具输出里；必须与 `locale/zh.json` 的 `meta.description` **逐字相同**（以英文为主的包取 `locale/en.json`） | 两处口径不同 → 日志里一句、卡片上另一句，改文案时必漏一处 |
| `type` | **不要改**（`module`） | 让 `lib/index.js` 按 ESM 解析 | 删掉或改 `commonjs` → `import/export` 语法报错 |
| `main` / `exports` | 一般不改 | 插件入口固定为 `lib/index.js` | 指向不存在的文件 → 加载失败 |
| `files` | **必查** | 打包白名单，决定「装完之后包里有什么」 | 漏 `skills/` → 无技能；漏 `lib/` 或 `cordis.patch.yml` → 装不上；漏 `locale/` → 无文案；漏 `icon.svg` → 无图标 |
| `icon` | **必查** | 包图标路径，相对包根 | 指向不存在的文件 → 卡片无图标 |
| `dsh.bundle.patch` | **不要改** | DSH 判定「这是组合包」的唯一开关 | 删了 → 变成普通依赖，装了也白装 |
| `author` | 建议改 | 展示用 | 留着 `<作者>` 占位会让人以为没配完 |
| `license` | 按组织要求 | 内网包也建议明确 | 缺省不影响安装 |
| `private` | **必须为 `false`** | 可发布性 | `true` → 市场认为不可发布 |
| `dependencies` / `devDependencies` | **不要加** | 骨架是零依赖设计 | 安装环境 registry 可能取不到 → `ERR_PNPM_FETCH_404` |

已有 `package.json` 时按字段合并，不要整份覆盖：保留原 `name` / `version` / `description`，补齐上表中「必查 / 必改」项；`files` 数组要**追加**而不是覆盖原有条目。原 `description` 与 `locale` 的简介不一致时，以 `locale` 的那句为准回填 `package.json`。

## 2 `cordis.patch.yml` —— 安装时插入哪一行插件

Cordis 的 patch 层：组合包被安装时，向 DSH 的组合里 `insert` 一条插件记录。

| 字段 | 是否要改 | 作用 | 改错/不改的后果 |
|---|---|---|---|
| `- insert:` 的层级与 2 空格缩进 | **保持** | YAML 结构 | 缩进错 → 整份 patch 解析失败，插件不加载 |
| `id` | **必改** | patch 条目的稳定标识 | 一般与包名一致；重复时难以定位问题 |
| `name` | **必改** | 要加载的模块名（pnpm 按它在 `node_modules` 里找包） | 与 `package.json` 的 `name` 不一致 → 插件找不到 |
| `config.providerName` | 一般**保持注释** | 覆盖 `lib/index.js` 里的提供方名 | 两处都写不同值时以 `config` 为准，容易看错 |
| `config.skillsDir` | 一般**不加** | 用绝对路径覆盖技能根目录 | 写了相对路径会按进程 cwd 解析，换机器即失效；只有技能不在包内 `skills/` 时才用 |
| 开头注释里的仓库地址/包名 | 建议重写 | 纯注释，不影响运行 | 会把后续维护者指向原作者的仓库 |

YAML 细节：值里含 `:` `#` `@` 时用单引号包起来；只用空格缩进，不要 Tab。

## 3 `lib/index.js` —— 技能提供方（插件主体）

零依赖 Cordis 插件，只 import Node 内置模块：`apply()` 注册提供方，`list()` 扫目录并解析 frontmatter，`get()` 在被真正调用时才读正文。逻辑本身通常不需要改。

| 位置 | 是否要改 | 作用 | 改错/不改的后果 |
|---|---|---|---|
| 模块头注释 | 建议改 | 说明这个包是什么 | 会把维护者指向原项目 |
| `export const name` | **必改** | 插件名（Cordis 标识、日志前缀） | 真正决定加载的是 patch 的 `name`；这里不一致只会让日志与包名对不上 |
| `export const inject = ['skills']` | **不要改** | 声明依赖技能注册表 | 改名 → 注入不到 `ctx.skills`，`apply` 抛错 |
| `DEFAULT_PROVIDER_NAME` | **必改** | 技能摘要里的 `provider` | 留旧值 → 新项目里来源标识是别人的名字，多包共存时无法区分 |
| `BUNDLED_RANK = 600` | 一般**不改** | 同名技能冲突的排序档位 | 随手改会改变同名技能谁被选中 |
| `SOURCE = 'bundled'` | 一般不改 | 条目来源标记 | 纯展示语义 |
| `SKILL_NAME` 正则 | 视命名规范 | 技能名合法字符集 | 技能名含下划线/大写 → 被静默跳过（只有 warn） |
| `DEFAULT_SKILLS_DIR` | 一般不改 | 技能根 = 包内 `../skills/`，用 `import.meta.url` 解析 | 改成绝对路径或相对 cwd 的路径 → 换机器/换包管理器就找不到技能 |
| `parseSkillFile` / `parseFrontmatter` | 谨慎 | 只解析平坦 `key: value` 与 `|` / `>` 块标量 | 技能 frontmatter 用了列表或嵌套 → 那些字段被忽略；缺 `name`/`description` → 技能被跳过 |
| `list()` / `get()` 的返回对象 | 谨慎 | 目录条目（轻）与完整正文（含 `content`） | 新增字段必须**两处都加**，只改 `list()` 会出现「目录里有、调用后丢」 |

## 4 `locale/en.json`、`locale/zh.json` —— 卡片文案

按语言存放卡片标题与简介，DSH 依语言挑对应文件。

| 字段 | 是否要改 | 作用 | 改错/不改的后果 |
|---|---|---|---|
| `meta.title` | **必改** | 卡片标题（≤ 30 字符） | 与市场侧登记的标题不一致 → 市场页与已安装列表文案对不上 |
| `meta.description` | **必改** | 一句话简介（≤ 140 字符，含技能清单）；与 `package.json` 的 `description` 逐字相同 | 与 `package.json` 口径不同 → 仓库自述和卡片各说一套，改文案必漏一处 |
| 外层结构 `{ "meta": { ... } }` | **不要改** | DSH 按这个键名读 | 改结构/改名 → 文案读不到，卡片回退成包名 |
| 文件名与目录 `locale/<lang>.json` | **不要改** | 语言代码即文件名 | 改名 → 该语言不生效 |

- `meta.description` 与 `package.json` 的 `description` 是**同一句话**：先定这一句，再两处抄同一份；以中文为主就对齐 `zh`，以英文为主就对齐 `en`。
- 两个文件的**键集合必须一致**；新增语言就加 `locale/<lang>.json`（`files` 里是目录级 `locale/`，会自动带上）。
- JSON 不允许注释和尾逗号，UTF-8 无 BOM。
- 改完没生效时先怀疑：键名大小写、文件名、以及**有没有重启 DSH**。

## 5 `icon.svg` —— 组合包图标

`package.json` 的 `icon` 指向它，DSH 用它渲染插件卡片。

- **按单位替换**：模板里是集团标志（`aria-label="中国交建"`），本集团单位可沿用；其他单位必须替换，直接沿用等于冒用商标。取不到图时停下问用户。
- 保持 SVG、`viewBox="0 0 256 256"`、正方形；去掉写死的浅色背景（深浅主题下都要可读）；不要外链字体/图片，不要内嵌脚本。
- 用 PNG 时同时改 `package.json` 的 `icon` 与 `files`；建议仍命名为 `icon.svg`，减少漏改点。
- 最容易漏：`icon` 指向 `./icon.svg`，而文件夹里只拷了 `logo.png`，图标就悬空了。用 `npm pack --dry-run` 对一遍。

## 6 `skills/`（模板故意不含，目标项目自带）

- 结构 `skills/<kebab-case-name>/SKILL.md`，**只扫一层**。
- frontmatter 必须 `---` 开头，`name` 与 `description` 必填；目录名与 `name` 一致。
- 技能引用的附件放同一目录，随包分发。
- 不要为了「让骨架跑通」改技能正文。

## 7 目标仓库根的 `AGENTS.md`

不参与打包（不在 `files` 里），留给后续的人/AI。按 `SKILL.md` 的 Step 6 维护：文件不存在则新建；已有标题含 `DSH` 与 `组合包` 的小节就地更新；只写 DSH 部分，不写、不改 WorkBuddy 部分。

小节除当前取值外，还要写入「如何更新」流程（模式判定、按场景改字段、版本策略、自检命令、交付与市场刷新），完整模板以 `SKILL.md` 的 Step 6 为准。
