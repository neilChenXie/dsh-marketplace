---
name: dsh-plugin-creator
description: 把技能仓库改造成 DSH 市场可安装的组合包（bundle）插件——复制零依赖骨架（package.json、cordis.patch.yml、lib/index.js、locale、icon.svg）、替换占位值、核对包名与提供方名一致性并自检打包内容；骨架已就位时，也负责后续发版更新（升版本、改文案或图标、增删技能后重新打包自检）。当用户提出「把这个技能仓库做成 DSH 插件」「加组合包骨架」「让这个仓库能被市场安装」「配置 dsh.bundle.patch / cordis.patch.yml / 技能提供方」，或要求给组合包「发版」「升个版本」「改了技能 / 文案 / 图标要重新发布」时使用。
---

# DSH 组合包（插件）改造与更新

把一个「只有 `skills/<name>/SKILL.md`」的技能仓库，改造成 DSH 市场可安装的 git 包：安装后每个技能出现在会话技能目录，卸载后整体消失。产物是仓库根的 6 个骨架文件，无构建步骤、无第三方依赖。

骨架落地后，同一个技能也负责后续发版：按变更挑字段、升版本、重新自检。

## 硬性规则

1. **占位值必须清零**。模板里的 `<包名>`、`<提供方名>`、`<作者>`、`<仓库地址>` 必须全部换成目标项目的真实取值，交付时不许有尖括号占位残留；`四航院`、`中国交建` 属本单位既有口径，可保留。完整清单见 `references/skeleton-fields.md`。
2. **包名三处一致**：`package.json` 的 `name` = `cordis.patch.yml` 的 `id` 与 `name` = `lib/index.js` 的 `name`。
3. **`description` 与卡片简介同一句话**：`package.json` 的 `description` 必须与 `locale/zh.json` 的 `meta.description` **逐字相同**（以英文为主的包取 `locale/en.json`）；改一处必须同时改另一处，不许出现两套口径。
4. **提供方名只留一处真相**：写在 `lib/index.js` 的 `DEFAULT_PROVIDER_NAME`；`cordis.patch.yml` 的 `config.providerName` 保持注释。两处都写就必须同值。
5. **骨架放仓库根**，与 `skills/` 同级。确需放子目录时，市场侧登记必须写 `repository.directory`，且该目录内自带 `skills/`。
6. **不改 `skills/` 正文**：是骨架适配技能，不是反过来。技能名不合 kebab-case 时只报告，不擅自改名。
7. **零依赖**：`lib/index.js` 只 import Node 内置模块（`node:fs/promises`、`node:path`、`node:url`）；不写 `dependencies` / `devDependencies`。
8. **`version` 是精确 SemVer**（`1.0.0`，不能带 `^` `~` `*`），`private` 为 `false`。
9. **图标默认沿用模板里的集团标志**（本单位属集团）；换单位或换包专属图标时才替换，且不要外链图片/字体、不要内嵌脚本（内网离线环境会渲染失败）。
10. **更新走最小改动**：骨架已就位时只改本次变更涉及的字段，包名、提供方名、卡片文案与需求无关就不动；改包名等于换了一个包，必须升主版本号并先与用户确认。

## 两种模式

| 模式 | 判定（看仓库根的事实，不看用户措辞） | 差别 |
|---|---|---|
| 初始化 | 没有 `package.json`，或有了但不含 `dsh.bundle.patch` | 拟包名与文案并等用户确认；替换全部占位值；起始版本 `1.0.0` |
| 更新 | `package.json` 含 `dsh.bundle.patch`，且 `cordis.patch.yml`、`lib/index.js` 都在 | 沿用现有包名、提供方名与文案，不重新确认；只改本次涉及的字段；必须升版本 |

用户说「更新」但仓库里没有骨架，按初始化走；反之亦然。两种模式共用同一条流水线，下面每步只在有差异处标注。

## 工作流

### Step 0 探测目标仓库

先确认目标仓库根有 `skills/`：

- 列 `skills/` 的第一层子目录名（加载器**只扫一层，不递归**），得到技能清单；
- 读每个 `skills/<name>/SKILL.md` 的 frontmatter：缺 `name` / `description`，或 `name` 不匹配 `^[a-z0-9]+(-[a-z0-9]+)*$` 的技能会被**静默跳过**，先列出来告诉用户；
- 记录 `package.json` / `cordis.patch.yml` / `lib/index.js` 是否已存在，据此定模式；
- 判定为**更新**时再抄一份现状：`name`、当前 `version`、`DEFAULT_PROVIDER_NAME`、中英文案。后面只在这份现状上做增量，不顺手统一命名或改写文案。

技能数为 0 时停下说明「能装，但装完看不到任何技能」，不要在缺技能时造骨架。

### Step 1 定包名与卡片文案（仅初始化）

**更新模式跳过本步**：名称与文案已经存在，不重新拟稿、不重新确认；只有用户明确要求改文案或改包名时才回来做，改包名前先确认并升主版本号。

初始化时这一步**只给候选、不写文件**。依据技能名与各 SKILL.md 的 `description`，拟「包名 + 中英标题 + 中英简介」，一次列 2 组合适的候选，最后一项固定为「自定义：由我输入包名与文案」，然后停下等确认。

- 包名小写 kebab-case，说清领域，不堆 `skills` 后缀，不与其他组合包重名；
- 标题 ≤ 30 字符；简介 ≤ 140 字符；
- 简介先一句话讲能干什么，再补技能清单：中文 `技能：a、b`，英文 `Skills: a, b.`，收尾用中文句号 / 英文句点；
- 技能清单与该仓库 `skills/` 第一层目录名**完全一致**，不漏、不缩写、不写已删的；技能名英文原样保留；
- 中英两份语义一致、键集合相同。

包名一旦落盘，改名要连带 `cordis.patch.yml` 与 `lib/index.js` 一起改，所以**没确认之前不要动 `package.json`**。

### Step 2 落骨架

- **初始化**：把 `assets/bundle-template/` 下的 6 个文件复制到目标仓库根（`lib/`、`locale/` 目录一并创建）：

  ```text
  package.json   cordis.patch.yml   lib/index.js   locale/en.json   locale/zh.json   icon.svg
  ```

- **更新**：跳过复制。只在发现文件缺失时（如 `icon.svg`、`locale/en.json`、`lib/index.js` 被删）按模板补齐，其余文件不动。

目标仓库**已有 `package.json`** 时不要整份覆盖：保留原有 `name` / `version` / `description`，只补 `type: module`、`main`、`exports`、`files`、`icon`、`dsh.bundle.patch`、`private: false`。

### Step 3 逐字段改写

- **初始化**：按 `references/skeleton-fields.md` 的全表改写 6 个文件——`package.json`（name / description＝与卡片简介同一句 / author / files）、`cordis.patch.yml`（id / name / 注释里的仓库地址）、`lib/index.js`（模块头注释、`export const name`、`DEFAULT_PROVIDER_NAME`）、`locale/{en,zh}.json`（`meta.title` / `meta.description`）、`icon.svg`（换成目标单位图标）。
- **更新**：按 `references/update-and-check.md` 第 1 节挑字段，**只改本次变更涉及的那几个**；没提到的字段一个都不动，尤其不要重写 `name`、`DEFAULT_PROVIDER_NAME`、`meta.*`。动到简介时，`locale` 的 `meta.description` 与 `package.json` 的 `description` 必须一起改。

`files` 白名单必查：漏 `skills/` → 装完无技能；漏 `lib/` 或 `cordis.patch.yml` → 装不上；漏 `locale/` → 无卡片文案；漏 `icon.svg` → 卡片无图标。

需要换图标却取不到合规图时停下向用户要图，不要凭空生成、不要改用别家单位标志。

### Step 4 定版本号

`version` 必须是精确 SemVer（不能带 `^` `~` `*`）。

- **初始化**：`1.0.0`。
- **更新**：按 `references/update-and-check.md` 第 2 节升位——只改技能正文 / 附件 / 文案 → 修订号；新增技能 → 次版本号；删技能、改包名或提供方名 → 主版本号。

版本没变，市场判断不出「有新版本」，同一版本也不能重复发布。

### Step 5 自检

在目标仓库根执行：

```powershell
node -e "JSON.parse(require('fs').readFileSync('package.json','utf8'));console.log('package.json ok')"
node -e "JSON.parse(require('fs').readFileSync('locale/zh.json','utf8'));JSON.parse(require('fs').readFileSync('locale/en.json','utf8'));console.log('locale ok')"
node -e "import('./lib/index.js').then(m=>console.log('plugin:',m.name,'inject:',m.inject))"
node -e "const fs=require('fs'),r=f=>JSON.parse(fs.readFileSync(f,'utf8'));const d=r('package.json').description;console.log('description 与 locale 一致:',['zh','en'].filter(l=>r('locale/'+l+'.json').meta.description===d).join('/')||'否')"
npm pack --dry-run
```

- 第 3 条必须打印 `plugin: <包名> inject: [ 'skills' ]`，且与 `package.json` 的 `name` 一致；
- 第 4 条必须打印 `description 与 locale 一致: zh`（或 `en`），打印 `否` 说明两处口径不同，回去对齐；
- `npm pack --dry-run` 的文件列表里要有 `skills/`、`lib/index.js`、`locale/*.json`、`cordis.patch.yml`、`icon.svg`；
- 初始化后再全仓库搜一遍占位值，应 0 命中；更新时确认新 `version` 大于改前的值；
- 逐条过 `references/update-and-check.md` 的收尾清单。

### Step 6 维护 AGENTS.md

在目标仓库根维护 `AGENTS.md` 的 **DSH 组合包** 小节；**文件不存在则新建**（写 `# AGENTS.md` 标题后接本小节）。只写 DSH 部分，不写、不改 其他部分。

小节内容以本 SKILL.md 为蓝本，至少包含：

1. **当前取值**：包名（三处一致）、提供方名、当前 `version`、中英卡片文案、技能清单、图标来源；
2. **如何更新**：模式判定 → 按场景改字段 → 升版本 → 自检 → 交付与市场刷新，并注明完整流程见本技能 `SKILL.md`；
3. **按场景改字段**：只改正文 / 新增技能 / 删除或重命名技能 / 改包名 / 改提供方名 / 改文案 / 换图标；
4. **版本策略**与**自检命令**；
5. **禁止事项**：不改 `skills/` 正文、零依赖、不生成 `marketplace.json`、不代跑 `git push`。

- 用固定标题 `## DSH 组合包` 定位：已有标题含 `DSH` 与 `组合包` 的小节就地更新（不重复追加、不整节重写），没有则在文件末尾追加，不动其他内容；
- 占位值要换成真实取值，交付时 `AGENTS.md` 里同样不许留尖括号；
- 更新模式下同步刷新小节里的 `version`、技能清单、文案与流程说明，保持与本 SKILL.md 一致；
- `AGENTS.md` 不参与打包：不要写进 `package.json` 的 `files`。

小节模板（`…` 处填本次最终取值）：

````markdown
## DSH 组合包

本项目以 DSH 组合包（Cordis bundle）形态分发；完整流程与字段说明见技能 `dsh-plugin-creator` 的 `SKILL.md`。

### 当前取值

| 项 | 取值 |
|---|---|
| 包名 / patch `id` / 插件 `name` | `<包名>`（三处一致） |
| 提供方名 | `<提供方名>`（唯一真相在 `lib/index.js` 的 `DEFAULT_PROVIDER_NAME`） |
| 当前版本 | `<version>` |
| 卡片文案 | 中文「…」/ 英文「…」 |
| 技能清单 | `a`、`b` |
| 图标 | `<来源与合规依据>` |

### 如何更新

1. **判定模式**：`package.json` 含 `dsh.bundle.patch`，且 `cordis.patch.yml`、`lib/index.js` 都在 → 更新；否则按新建补齐骨架。
2. **只改涉及的字段**：技能正文 / 新增技能 / 删除或重命名技能 / 包名 / 提供方名 / 卡片文案 / 图标；包名三处同步，`description` 与 `locale` 的 `meta.description` 逐字相同，`files` 覆盖 `lib/`、`skills/`、`locale/`、`cordis.patch.yml`、`icon.svg`。
3. **升版本**（精确 SemVer）：改正文、附件或文案 → 修订号；新增技能 → 次版本号；删技能、改包名或提供方名 → 主版本号。
4. **自检**（仓库根执行）：

   ```powershell
   node -e "JSON.parse(require('fs').readFileSync('package.json','utf8'));console.log('package.json ok')"
   node -e "JSON.parse(require('fs').readFileSync('locale/zh.json','utf8'));JSON.parse(require('fs').readFileSync('locale/en.json','utf8'));console.log('locale ok')"
   node -e "import('./lib/index.js').then(m=>console.log('plugin:',m.name,'inject:',m.inject))"
   node -e "const fs=require('fs'),r=f=>JSON.parse(fs.readFileSync(f,'utf8'));const d=r('package.json').description;console.log('description 与 locale 一致:',['zh','en'].filter(l=>r('locale/'+l+'.json').meta.description===d).join('/')||'否')"
   npm pack --dry-run
   ```

   要求：第 3 条输出 `plugin: <包名> inject: [ 'skills' ]`；第 4 条输出 `zh` 或 `en`；`npm pack` 列表含 `skills/`、`lib/index.js`、`locale/*.json`、`cordis.patch.yml`、`icon.svg`；占位值 0 命中。

5. **交付**：报告模式、包名、版本（改前 → 改后）、提供方名、技能清单、自检结果；`git add` / `git commit` 由用户执行，不代跑 `git push`；推送后在 DSH 刷新索引并重装组合包。

### 禁止事项

不改 `skills/` 正文；不加第三方依赖；不生成 `marketplace.json`；不把版本写成 `^` / `~` / `*`。
````

### Step 7 交付

报告：模式（初始化 / 更新）、包名、版本（更新时给出改前 → 改后）、提供方名、技能清单（与该提交 `skills/` 一致）、五项自检结果、图标来源、AGENTS.md 维护结果（新建 / 更新 DSH 小节）。

需要用户自己执行（**不要代跑**）：

```powershell
git add -A
git commit -m "chore: 添加 DSH 组合包骨架"   # 更新时用 "chore: 发布 <包名> v<版本>"
git push
```

推送后的市场登记（`market-list.json`）与索引刷新属于市场仓库的职责，本技能不代做；只提醒用户：`repository.url` 必须是 https，`ref` 用分支或 40 位提交，**更新后要在 DSH 里刷新索引并重装组合包**，新版本与新正文才会生效（旧正文会留在已开的会话里）。

## 资源

- `assets/bundle-template/`：6 个骨架文件原件（保留尖括号占位），复制后逐项替换。
- `references/load-chain.md`：加载链路、断点表现、`skills/` 扫描规则、允许的 frontmatter 字段。
- `references/skeleton-fields.md`：初始化模式的主线——逐字段说明、占位值清单、图标规则、目标仓库 `AGENTS.md` 的「DSH 组合包」小节（当前取值 + 如何更新）。
- `references/update-and-check.md`：更新模式的主线——场景对照表、版本号策略、收尾清单、排错表、禁止事项。
