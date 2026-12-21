---
name: skill-publish-guide
description: "生成符合 Skill Market 规范的 skill 包，并按 GitHub 或本地 zip 完成自动上传。"
---

# 技能发布指南

帮用户把一份 skill 做成 Skill Market 能收的包，并替用户提交。

## 动手前先问

生成文件之前，先问用户一句：

> 上传完成后，zip 包和仓库要保留吗？

按用户的回答处理：留就留着并告诉路径，不留就在确认上传成功后删掉。不要自己替他决定。

## 包的结构

不管走哪条上传路径，下面三个文件必须在**根目录**，不能套在文件夹里：

```text
你给这个名字/
  skill.json
  SKILL.md
  README.md
```

- `skill.json`：市场读的元数据
- `SKILL.md`：给你的 agent 读的操作说明，开头必须有 YAML front matter
- `README.md`：给人看的说明，UTF-8 编码

## skill.json

```json
{
  "name": "my-skill",
  "displayName": "我的技能",
  "description": "一句话说清这个技能做什么，给谁用。",
  "version": "1.0.0",
  "category": "automation",
  "tags": ["python", "api"]
}
```

- `name`：也就是 slug，只能是小写字母、数字和 `-`，长度 1～64。它会进目录名和对象路径。
- `displayName`：中文名，**必须写**，审核通过时要用到。
- `description`：1～1024 字。
- `version`：非空字符串，习惯写 `x.y.z`。
- `category`：从下面分类表里选一个 slug。
- `tags`：非空字符串数组，元素都从下面标签表里选。

### 当前分类表

| slug | 名称 |
| --- | --- |
| web-dev | Web开发 |
| data-ai | 数据与AI |
| automation | 自动化工具 |
| productivity | 效率工具 |
| devops | 运维与部署 |
| ai-teach | ai教学 |

### 当前标签表

| slug | 名称 |
| --- | --- |
| python | Python |
| javascript | JavaScript |
| email | 邮件 |
| crawler | 爬虫 |
| api | API |
| ai | 人工智能 |
| webhook | Webhook |
| report | 报表 |
| excel | Excel |
| pdf | PDF |
| automation | 自动化 |
| smtp | SMTP |
| attachment | 附件 |

以上两张表取自 2026-12-16。上传前**必须**再查一次最新的：

```bash
curl -s "$SERVER/api/v1/skills/All_categories"
curl -s "$SERVER/api/v1/skills/All_Tags"
```

`SERVER` 默认是 `http://59.110.24.240:8000`，用户指定了别的就按用户的。

## SKILL.md

开头必须是 YAML front matter，`name` 和 `description` 要和 `skill.json` **完全一致**：

```markdown
---
name: my-skill
description: "一句话说清这个技能做什么，给谁用。"
---

# 我的技能

## 什么时候用
...

## 怎么做
1. ...
2. ...
```

正文写给执行它的 agent 看：什么时候用、步骤、规则、例子。别写成长篇散文。

## README.md

写给人看的中文说明：这个技能做什么、装完怎么触发、有什么例子。UTF-8 编码，别用 GBK。

## 红线

提交前自己检查一遍，这几种会让审核直接失败或退回来：

- **路径**：文件名里不能有 `..`、单独的 `.`、`//`、绝对路径 `/...`；不要带 `.DS_Store`、`.git` 这类隐藏目录。
- **文件类型**：只放文本类文件（md、json、txt、示例代码）。不要放二进制、可执行文件，**zip 里不能再套 zip**。
- **位置**：`skill.json`、`SKILL.md`、`README.md` 必须在包的根目录，套一层文件夹就找不到。
- **大小**：zip 不超过 50MB，解压后不超过 100MB。
- **名字一致**：`skill.json` 的 `name` 和 `SKILL.md` front matter 的 `name` 相同；两个 `description` 也要相同。
- **分类/标签**：只用上面表里的 slug。分类不在表里会直接报错，标签不在表里会被忽略。
- **读取表格**: 不能搞记忆读取，每次都要看是否最新的skill版本更新，导致的表格变化，禁止搞记忆。

## 上传

### 先登录拿 token

所有上传接口都要 `Authorization: Bearer <token>`。

用户装了 `skillctl` 并且登过的话，token 就在 `~/.skillctl/config.json` 里：

```bash
TOKEN=$(python3 -c "import json,os;print(json.load(open(os.path.expanduser('~/.skillctl/config.json')))['token'])")
```

没有的话，让用户先跑 `skillctl auth login`，或者用邮箱密码换一次：

```bash
TOKEN=$(curl -s -X POST "$SERVER/api/v1/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"email":"用户邮箱","password":"用户密码"}' \
  | python3 -c "import sys,json;print(json.load(sys.stdin)['token'])")
```

token 放变量里用，不要写进 skill 文件，也不要提交到仓库。

### 优先走 GitHub

先把包做成一个文件夹，三个文件在仓库根目录，然后推送。

**但不要先建仓库。** 先试连通：

```bash
curl -sI https://github.com | head -1
git ls-remote https://github.com/<owner>/<repo>.git
```

能连通再建库、推送；连不通就直接换成本地 zip 上传，别先建一个可能用不了的仓库。

仓库准备好后，提交给市场（`url1` 是 query 参数，不是 JSON body）：

```bash
curl -s -X POST "$SERVER/api/v1/skills/GitHub_post" \
  -H "Authorization: Bearer $TOKEN" \
  -G --data-urlencode "url1=https://github.com/<owner>/<repo>"
```

链接只认 `https://github.com/{owner}/{repo}` 这一种形状。

### 连不上 GitHub，就本地上传 zip

在三个文件所在的目录里打包，**不要把目录本身也打进去**：

```bash
cd <skill 所在目录>
zip -r ../<slug>.zip skill.json SKILL.md README.md
```

然后上传。接口的表单字段名必须是 `upload_zip`：

```bash
curl -s -X POST "$SERVER/api/v1/skills/upload_zip" \
  -H "Authorization: Bearer $TOKEN" \
  -F "upload_zip=@<slug>.zip"
```

`skill.json` 里的字段已经够用，表单里不用再填 name、version 之类。

## 上传之后

提交成功不等于上架。新版本会先进入**待审核**状态，要管理员在审核台通过后才对所有人可见。告诉用户这一点。

然后按开头问的：用户要留就保留 zip/仓库并告诉他位置，不要了就在确认上传成功后删掉。

## 常见失败

| 报错/现象 | 原因 | 修法 |
| --- | --- | --- |
| 缺 `skill.json` / `SKILL.md` | 三个文件套在子文件夹里 | 进入该文件夹再 zip，或让它们在仓库根目录 |
| `skill.json` 校验失败 | 缺字段、类型不对、`name` 带大写/空格 | 按模板重写，`name` 只用小写字母数字 `-` |
| `SKILL.md` 校验失败 | 开头没有 `---` front matter，或 name/description 对不上 | 补 front matter，与 `skill.json` 保持一致 |
| 分类不存在 | `category` 不在分类表 | 换成表里的 slug |
| 401 | token 过期或没带 | 重新登录，带 `Authorization: Bearer` |
| 上传后没显示 | 还在待审核 | 等管理员通过 |
