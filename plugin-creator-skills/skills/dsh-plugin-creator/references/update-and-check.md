# 更新、发版与自检

本文是**更新模式**的明细：流水线与模式判定见 `SKILL.md` 的「两种模式」与 Step 0–7，这里只补更新特有的内容——按场景挑字段、版本号怎么升、收尾清单、排错。

## 1 骨架已就位后，只按场景改字段

不要动骨架结构，按触发场景改：

| 触发场景 | 必改 | 连带要改 / 说明 |
|---|---|---|
| 只改进技能正文或附件 | `package.json` 的 `version` | 内容变了版本必须递增，否则市场判断不出「有新版本」；同一版本不能重复发布 |
| 新增 `skills/<name>/` | `version`（次版本号） | 技能随包自动被发现，不用登记；但 `locale/` 里点名了技能，简介要同步 |
| 删除或重命名技能 | `version`（主版本号） | 技能名取自 frontmatter 的 `name`；改名等于「旧技能消失 + 新技能出现」，重装后旧名不再可用 |
| 改包名 | `package.json` 的 `name` + `cordis.patch.yml` 的 `id`/`name` + `lib/index.js` 的 `name` + `version`（主版本号） | 等同于换了一个包：旧包要卸载，市场侧登记也要跟着改 |
| 改提供方名 | `lib/index.js` 的 `DEFAULT_PROVIDER_NAME`，或 `cordis.patch.yml` 的 `config.providerName`（二选一） | 只影响技能来源标识；同机多包共存时不要重名 |
| 改卡片标题/简介 | `locale/en.json`、`locale/zh.json` 的 `meta.*` + `package.json` 的 `description` + `version` | 两种语言同时改、键集合一致；`description` 与 `meta.description` 逐字相同；市场侧登记同步 |
| 换图标 | `icon.svg` + `package.json` 的 `icon` / `files` + `version` | 只换文件不改 `icon`/`files` → 仍无图标或图标没进包 |
| 放宽技能命名规则 | `lib/index.js` 的 `SKILL_NAME` + 目录名 + 技能 `name` + `version` | 否则不合规的技能继续被静默跳过 |
| 新增顶层目录（如 `assets/`） | `package.json` 的 `files` | 不进白名单就打不进包，装完缺文件 |

**通常不用改**：`dsh.bundle.patch`、`main`、`exports`、`type`、`inject`、`list()`/`get()` 与 frontmatter 解析逻辑、`BUNDLED_RANK`、`DEFAULT_SKILLS_DIR`。

## 2 版本号策略

`version` 必须是精确 SemVer（`1.2.3`，不能带 `^` `~` `*`）。

| 变更 | 升哪一位 |
|---|---|
| 只改技能正文、附件、文案 | 修订号（patch） |
| 新增技能或能力 | 次版本号（minor） |
| 删技能、改包名、改提供方名等破坏性变更 | 主版本号（major） |

## 3 收尾清单（每次交付前逐条过）

- [ ] `package.json` 的 `name` = `cordis.patch.yml` 的 `id` / `name` = `lib/index.js` 的 `name`；
- [ ] 提供方名只有一处真相（`DEFAULT_PROVIDER_NAME`，或与 `config.providerName` 同值）；
- [ ] `version` 是精确 SemVer，`private` 为 `false`；
- [ ] `files` 覆盖 `lib/`、`skills/`、`locale/`、`cordis.patch.yml`、`icon.svg`；
- [ ] `icon` 与 `dsh.bundle.patch` 指向的文件真实存在；
- [ ] `locale/{en,zh}.json` 键集合一致，`meta.*` 与市场登记文案语义相同；
- [ ] `package.json` 的 `description` 与 `locale/zh.json`（或 `en`）的 `meta.description` 逐字相同；
- [ ] 占位值 0 命中（`<包名>`、`<提供方名>`、`<作者>`、`<仓库地址>`）；
- [ ] `skills/` 下每个 `SKILL.md` 的 `name` 合法且与目录名一致，`description` 非空；
- [ ] 包名 / 提供方名 / 技能名不与已有组合包冲突；
- [ ] 自检五项全绿（见第 4 节）。

## 4 自检命令

```powershell
cd <目标仓库根>

# 1) JSON 语法
node -e "JSON.parse(require('fs').readFileSync('package.json','utf8'));console.log('package.json ok')"
node -e "JSON.parse(require('fs').readFileSync('locale/zh.json','utf8'));JSON.parse(require('fs').readFileSync('locale/en.json','utf8'));console.log('locale ok')"

# 2) 插件能加载、导出的名字对不对（不用装 DSH）
node -e "import('./lib/index.js').then(m=>console.log('plugin:',m.name,'inject:',m.inject))"

# 3) 打包内容是否完整（重点看 skills/、lib/、locale/、cordis.patch.yml、icon.svg 都在）
npm pack --dry-run

# 4) 占位值残留
rg -n "<包名>|<提供方名>|<作者>|<仓库地址>" .

# 5) package.json 的 description 与卡片简介是否同一句（应打印 zh 或 en，不能是「否」）
node -e "const fs=require('fs'),r=f=>JSON.parse(fs.readFileSync(f,'utf8'));const d=r('package.json').description;console.log('description 与 locale 一致:',['zh','en'].filter(l=>r('locale/'+l+'.json').meta.description===d).join('/')||'否')"
```

YAML 没有本地校验器时，**装一次最稳**：`pnpm add "<仓库地址>#<40位提交>"`，看插件是否出现在组合里、技能是否列出来。

## 5 排错

| 现象 / 报错 | 原因 | 处理 |
|---|---|---|
| 装上了但没有任何技能 | `dsh.bundle.patch` 缺失，或 `files` 漏 `skills/` | 补 `dsh.bundle` 字段 / 白名单 |
| 技能全无、日志报找不到模块 | `cordis.patch.yml` 的 `name` ≠ `package.json` 的 `name` | 改成同一个包名 |
| 部分技能不出现，只有一行 warn | 该技能 frontmatter 缺 `name`/`description`，或名字不是 kebab-case | 修技能 frontmatter（不改正文逻辑） |
| `version 不是精确 SemVer` | 写了 `^1.0.2`、`1.0` | 改成精确版本号并重新 push |
| 市场判断不出新版本 | 内容变了但 `version` 没升 | 升版本号；同一版本不能重复发布 |
| 卡片无标题/简介，回退成包名 | `locale/` 结构被改、文件名写错 | 恢复 `{ "meta": {...} }` 与 `locale/<lang>.json` |
| 日志里的包自述与卡片简介不是同一句 | 只改了 `package.json`，或只改了 `locale` | 以 `locale` 那句为准，两处抄同一份 |
| 卡片无图标 | `icon` 指向不存在的文件，或 `files` 漏 `icon.svg` | 补文件 + 白名单 |
| `ERR_PNPM_FETCH_404` | 加了第三方 `dependencies`，安装环境取不到 registry | 删掉依赖，只用 Node 内置模块 |
| 技能正文改了但会话里仍是旧的 | `get()` 缓存或旧会话 | 重装组合包 + 重启 DSH + 重开会话 |
| 安装后技能根目录找不到 | `skillsDir` 写了相对路径，或骨架不在仓库根 | 删掉 `config.skillsDir`，把骨架放回仓库根 |
| `package.json` 在子目录里装不上 | 市场按**仓库根**读 | 移到根目录，或市场登记写 `repository.directory` 且子目录内自带 `skills/` |

## 6 不要做

- 不要往 `lib/` 或 `package.json` 加第三方依赖（安装环境可能没有可用的 registry）。
- 不要在 `package.json` 写 `"private": true`，也不要留 `^` / `~` 版本号。
- 不要把骨架放进子目录却不登记 `repository.directory`。
- 不要保留任何原有项目标识与文案（旧包名、旧提供方名、旧作者、别家单位的 logo）。
- 不要改 `skills/` 里的技能正文来「适配骨架」。
- 不要替用户执行 `git push`、`pnpm add` 等需要凭据或改环境的命令。
