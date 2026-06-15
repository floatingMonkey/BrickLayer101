# FileKiller — 个人填表 / 汇报 PPT 自动化助手

把你的个人信息存一次，以后各种表格、申报书、汇报 PPT 自动套填。
基于 [Claude Code](https://www.anthropic.com/claude-code) 在**你自己的电脑本地**运行——
数据不出本机，不上传任何服务器。

---

## 它能做什么

- **填表**：Word(.docx) / Excel(.xlsx) / 可填写 PDF —— 把空白表丢进来，自动用你的档案填好。
- **网页表单**：输出「字段 → 填什么」对照表，你复制粘贴。
- **论文列表**：存一次论文著录信息，任何表格按其要求的引用格式（GB/T 7714、APA、IEEE…）自动生成。
- **汇报 PPT**：版式固定的模板，自动套入内容。

格式不同、引用要求不同，它每次读懂目标表格再适配，不用你手动调。

---

## 准备工作（一次性）

### 1. 安装 Claude Code
按官方指引安装：https://docs.claude.com/claude-code
（需要 Node.js；Windows / macOS / Linux 均可。）

### 2. 获取本项目
```bash
git clone <本仓库地址>
cd FileKiller
```
或直接下载 zip 解压。建议放在一个**不会被云盘自动同步搅乱**的目录。

### 3. 建立你的个人档案
复制模板，重命名为 `profile.yaml`：
```bash
cp profile.template.yaml profile.yaml
```
然后用任意编辑器打开 `profile.yaml`，填入你的信息（姓名、单位、职称、学历、联系方式等）。
- 空字段留空即可，用到时工具会提醒补。
- 论文：参照 `publications_block.yaml` 的结构，把 `publications:` 段复制进 `profile.yaml` 末尾，逐篇填写。
- ⚠ `profile.yaml` 已被 `.gitignore` 排除，不会被提交。请勿把填好真实信息的版本传到公开仓库。

---

## 怎么用

在 FileKiller 目录下启动 Claude Code：
```bash
claude
```

### 首次建库（可选，快速录入）
如果你手上有以前填过的表格，丢进 `samples/` 文件夹，然后对 Claude 说：
> 读 CLAUDE.md 和 profile.yaml，再读 samples/ 里我填过的表格，把我的个人信息和论文著录信息抽出来补全 profile.yaml，冲突或缺失的逐项问我。

它会把散落在各表里的信息汇总进 `profile.yaml`，缺的列清单让你补。

### 填一张表
把空白表（.docx/.xlsx/可填写 .pdf）放进 FileKiller 目录，然后说：
> 用 profile.yaml 填一下「空白表.docx」，填好存到 output/，缺的字段留空并列出来。

去 `output/` 取填好的文件（文件名带 `_filled`）。

### 网页表单
把表单字段（文字 / 截图 / HTML）贴给 Claude，它输出「字段 → 填什么」对照表，你照着填。

### 做汇报 PPT
把版式固定的模板放进 `ppt_templates/`，然后说：
> 用 ppt_templates/ 里的 XX 模板做汇报 PPT，先列出待填槽位，个人信息从 profile.yaml 取，再问我要本次内容。
（建议把模板里要替换的地方写成 `{{项目名称}}` 这样的统一标记，套填最准。）

成品在 `ppt_output/`。

---

## 目录说明

| 目录/文件 | 用途 |
|---|---|
| `CLAUDE.md` | 工具规则，Claude Code 自动读取，无需改动 |
| `profile.template.yaml` | 档案模板，复制为 `profile.yaml` 填写 |
| `publications_block.yaml` | 论文条目结构模板 |
| `samples/` | 放以前填过的表格（建库用） |
| `output/` | 填好的表格输出 |
| `ppt_templates/` | PPT 模板 |
| `ppt_output/` | 填好的 PPT 输出 |

---

## 隐私

- 一切在你本机运行，个人信息不上传服务器。
- `profile.yaml`、`samples/`、`output/` 等含个人数据的内容已被 `.gitignore` 排除，不会被 git 提交。
- 身份证 / 护照 / 银行卡等极敏感信息建议不写进 `profile.yaml`，需要时单独管理。

---

## 常见问题

**Q：必须填满 profile.yaml 吗？**
不必。填多少用多少，缺的工具会在填表后列「需补充」清单。

**Q：扫描件 PDF 能填吗？**
当前只处理含表单域、能直接输入的可填写 PDF。纯图像扫描件暂不支持。

**Q：它会编造我没填的信息吗？**
不会。缺失字段一律留空并列清单，绝不杜撰。
