# 加载链路与契约

## 1 一条链路

```text
package.json 的 dsh.bundle.patch
      └─> cordis.patch.yml 的 insert 一行插件（name = 包名）
            └─> 加载 lib/index.js 的 apply()
                  └─> ctx.skills.registerProvider()
                        ├─ list() 扫包内 skills/*/SKILL.md ──> 会话技能目录出现这些技能
                        └─ get()  ──> 技能真正被调用时才读正文
```

| 断点 | 表现 |
|---|---|
| `dsh.bundle.patch` 缺失 | DSH 当成普通依赖：能装，但**不注册任何技能** |
| `cordis.patch.yml` 的 `name` ≠ 包名 | 插件加载失败（找不到模块），技能全无 |
| `files` 漏 `skills/` | 发布包里没有技能，装上也看不到 |
| `files` 漏 `lib/` 或 `cordis.patch.yml` | 装不上 |
| 技能 frontmatter 缺 `name` / `description` | 该技能被**静默跳过**（只有一行 warn 日志） |

## 2 谁读谁

| 文件 | 读它的角色 | 决定的事 |
|---|---|---|
| `package.json` | 安装器 / 市场 | 安装目标名、版本、打包白名单、是否组合包 |
| `cordis.patch.yml` | DSH 组合（Cordis patch 层） | 安装后插入哪一行插件、加载哪个模块 |
| `lib/index.js` | Cordis 运行时 | 技能从哪读、怎么解析、来源标识 |
| `locale/<lang>.json` | DSH / 市场 | 卡片标题与简介（**不是** `package.json` 的 `description`） |
| `icon.svg` | 市场 | 卡片图标 |
| `skills/<name>/SKILL.md` | 技能提供方 | 技能名、简介、正文、附件 |

## 3 `skills/` 扫描规则

- 只扫**一层**子目录，不递归；更深的目录不会被发现。目录名排序决定列表顺序。
- 每个技能一个 `SKILL.md`；文件名固定，不能是 `README.md`。
- 判定顺序：无 frontmatter → 跳过；`name` 缺失或空 → 跳过；`name` 不匹配 `^[a-z0-9]+(-[a-z0-9]+)*$` → 跳过；`description` 缺失或空 → 跳过。跳过的技能只有一行 warn 日志，UI 上不会报错。
- `list()` 只返回轻量目录条目，`get()` 才读正文：改 `SKILL.md` 立刻生效、不用重装；但**已打开的会话里仍是旧正文**，要新开会话。
- `resourceBase` 指向技能目录，附件放 `skills/<name>/` 内随包分发；不要用绝对路径引用包外文件。
- 没有 `skills/` 的仓库也能装，但装完看不到任何技能。

## 4 允许的 frontmatter 字段

| 字段 | 必填 | 说明 |
|---|---|---|
| `name` | 是 | kebab-case，与目录名一致（加载器认 frontmatter，不认目录名） |
| `description` | 是 | 决定技能何时被触发，写清用途与触发场景 |
| `when-to-use` / `whenToUse` | 否 | 两个键都认，优先 `whenToUse` |
| `user-invocable` | 否 | 默认 `true`；`false` 时用户不能手动调用 |
| `disable-model-invocation` | 否 | 默认 `false`；`true` 时模型不会自动选它 |

解析只支持**平坦** `key: value` 与 `|` / `>` 块标量。frontmatter 里写列表、嵌套对象会被忽略（不报错），所以不要在技能 frontmatter 里用它们。

要支持新字段，三步都改：`parseSkillFile()` 里解析 → `list()` 返回对象里带上 → `get()` 返回对象里带上。只改 `list()` 会出现「目录里有、调用后丢」。

## 5 提供方、rank、source

| 值 | 默认 | 语义 |
|---|---|---|
| `provider` / `DEFAULT_PROVIDER_NAME` | 包名 | 技能摘要里的来源标识，多包共存时用于区分；同机不要重名 |
| `rank` / `BUNDLED_RANK` | `600` | 同名技能冲突时的排序档位；600 与官方随包技能同档，即用户自己放的技能优先 |
| `source` | `'bundled'` | 纯展示标记 |
| `DEFAULT_SKILLS_DIR` | 包内 `../skills/` | 用 `import.meta.url` 解析，包被装到 pnpm 虚拟仓库任意位置都能找到；改成绝对路径或相对 cwd 的路径就会换机器失效 |
