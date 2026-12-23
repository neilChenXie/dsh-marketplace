# AGENTS.md

## DSH 组合包

本项目以 DSH 组合包（Cordis bundle）形态分发；完整流程与字段说明见技能 `dsh-plugin-creator` 的 `SKILL.md`。

### 当前取值

| 项 | 取值 |
|---|---|
| 包名 / patch `id` / 插件 `name` | `dsh-plugin-creator`（三处一致） |
| 提供方名 | `dsh-plugin-creator`（唯一真相在 `lib/index.js` 的 `DEFAULT_PROVIDER_NAME`） |
| 当前版本 | `1.0.0` |
| 卡片文案 | 中文「DSH 组合包创建器」/ 英文「DSH Plugin Creator」 |
| 技能清单 | `dsh-plugin-creator` |
| 图标 | 模板自带的集团标志（`icon.svg`，`aria-label="中国交建"`）；本单位属集团，按技能规则沿用 |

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

   要求：第 3 条输出 `plugin: dsh-plugin-creator inject: [ 'skills' ]`；第 4 条输出 `zh` 或 `en`；`npm pack` 列表含 `skills/`、`lib/index.js`、`locale/*.json`、`cordis.patch.yml`、`icon.svg`；占位值 0 命中。

5. **交付**：报告模式、包名、版本（改前 → 改后）、提供方名、技能清单、自检结果；`git add` / `git commit` 由用户执行，不代跑 `git push`；推送后在 DSH 刷新索引并重装组合包。

### 禁止事项

不改 `skills/` 正文；不加第三方依赖；不生成 `marketplace.json`；不把版本写成 `^` / `~` / `*`。