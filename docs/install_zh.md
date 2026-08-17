**本文档是 [`install.md`](install.md) 的中文翻译。** 如与英文原版有出入，以英文原版为准；翻译可能滞后于原版更新。

# 安装 Sage

有四种方式进入。它们的区别在于一件比便利更重要的事：**是否有
什么东西能证明你拿到的是你以为拿到的东西。** 这一点对每种方式都有
如实说明，包括答案是“什么都没有”的情况。

| 路径 | 它安装什么 | 完整性 |
|---|---|---|
| [脚本](#1-安装脚本) | 框架 + `sage` CLI | **经 sha256 校验**，失败即拒绝 |
| [插件](#2-claude-code-插件) | Claude Code 里的 Sage | GitHub 的传输层；没有校验和 |
| [内嵌](#3-内嵌进仓库vendored) | 你仓库里的一份固定副本 | **你的 git 历史就是证明** |
| [扩展包](#4-扩展包) | 可选的技能捆绑包 | 发布产物带校验和文件时**经 sha256 校验**；没有时大声警告 |

---

## 1. 安装脚本

```bash
curl -fsSL https://raw.githubusercontent.com/xoai/sage/main/install.sh | bash
```

**完整性：经过校验，而且宁可拒绝也不降级。** 脚本会下载
发布 tarball *和*它的 `checksums.txt`，然后用你机器上现有的 `sha256sum`、
`shasum` 或 `python3` 中的任何一个把两者进行比对。如果三个
都不存在，它不会耸耸肩继续——它会停下来：

> 未找到 SHA-256 工具（sha256sum、shasum 或 python3）。拒绝安装
> 未经校验的下载。

如果摘要不匹配，就什么都不安装，你现有的 Sage 保持
原封不动。

把 URL 管道进 `bash` 需要信任传输层和来源。如果你
不愿意，就下载 `install.sh`，读一遍，再运行它——它共 247 行，
校验逻辑就是顶部的那一段。

## 2. Claude Code 插件

```
/plugin marketplace add xoai/sage-marketplace
/plugin install sage@sage-marketplace
```

已经上线，而且这两条命令在本页宣称之前都**实际运行过**。它们安装的是
[sage@sage-marketplace](https://github.com/xoai/sage-marketplace)——v1.3.2，28 个技能，
5 个代理、3 个钩子事件、约 2,064 个常驻 token。

市场把插件固定到主仓库的 `plugin-dist` 分支（是分支，不是
标签），所以你拿到的永远是当前发布版，这里也没有会过期的
版本号。`release.py --dist-status` 会拿这个固定值与本仓库对照，**一旦
漂移即判失败**。

**完整性：GitHub 的传输层，仅此而已。** 这条路径上没有校验和。
插件是构建产物，每次发布都由 CI 强制推送到 `plugin-dist`，
你信任的是 GitHub 和生产它的那个工作流。每个插件市场
要求的都是同样的信任。值得知道的是，你正在
把这份信任延伸出去。

## 3. 内嵌进仓库（vendored）

```bash
sage init --vendor        # copies the framework into sage/ and commits it
```

**完整性：你自己的 git 历史。** 使用时不会获取任何东西，所以没有什么
能在你脚下变化。框架是你仓库跟踪的一树文件，`git diff`
就是审计。这是现有的最强保证，也是唯一一种在安装之后
即使上游仓库被删除、改写或攻破也能幸存的
方式。

代价是升级要由你自己执行（`sage update`），而一个没人更新
的内嵌副本就是一个悄悄腐烂的内嵌副本。

## 4. 扩展包

扩展包是可选的技能捆绑包，版本独立于框架。

```bash
sage add xoai/sage-product@v1.3.2 --all   # pinned to a tag — reproducible
sage add xoai/sage-product --all          # whatever is latest today
sage add ./some/local/checkout --all      # a local directory, unchanged
```

三个扩展包都已上线：[sage-product](https://github.com/xoai/sage-product)、
[sage-pack-authoring](https://github.com/xoai/sage-pack-authoring)、
[sage-autoresearch](https://github.com/xoai/sage-autoresearch)。

> `sage add ./packs/sage-product` **不再有效。** 扩展包在
> v1.3.2 离开了本仓库，现在住在各自的仓库里；`packs/` 是一个指针 README。请使用
> 上面的仓库形式。
>
> 在那之前的两个次版本里，`sage update` 会向用户打印 `sage add
> xoai/sage-product`——指向一个不存在的仓库。现在它能够解析了，
> 而且 `release.py --dist-status` 会问 GitHub 它是否仍然有效，而不是
> 想当然。

**完整性：发布产物带 `checksums.txt` 时经过校验；不带时也会
大声警告。**

- **存在 checksums.txt** → tarball 会与它进行校验，`sage add`
  在校验不匹配时**失败即拒绝**。什么都不安装；你现有的技能
  不受影响。
- **没有 checksums.txt** → 扩展包仍然会安装，但你会被明明白白地警告：
  你获取的是一个没有任何人为其作证（attest）的 tarball，且 `.sage/packs.lock` 会记录
  `sha256: unverified`。这不是留空白——空白读作*不适用*，而这里
  不是那么回事。

### `.sage/packs.lock`

每次扩展包安装都会记录它实际拿到了什么：

```json
{
  "version": 1,
  "packs": {
    "sage-product": {
      "source": "xoai/sage-product",
      "version": "v1.3.2",
      "sha256": "9f2c…",
      "skills": ["jtbd", "prd", "ux-review"],
      "installed": "2026-07-13"
    }
  }
}
```

把它提交进仓库。`sage/skills/skills.json` 已经记录了*一个*来源，但对于本地
安装，它记录的是**你机器上的绝对路径**——既不可移植，
也不是版本号。它无法回答*“你的 sage-product 和我的是否相同”*。而这个文件
可以。

### 不是技能的扩展包

`sage-autoresearch` 是一个 **Python 包**，不是技能捆绑包。它不带
`SKILL.md`，所以 `sage add` 无法交付它——`sage add` 交付的是技能：

```bash
pip install git+https://github.com/xoai/sage-autoresearch@v1.3.2
autoresearch --help          # or: python -m autoresearch --help
```

**不在 PyPI 上**——那条命令直接从带标签的发布版安装，而且它是一条
有效的命令。本页过去写的是 `pip install sage-autoresearch`，会 404：这个
包不在 PyPI 上，而且那个扩展包没有 `pyproject.toml`，所以它根本无法
通过任何方式安装。现在它有了真正的打包元数据。

---

## 应该用哪一种？

- **试用 Sage** → 安装脚本。它经过校验，而且只有一行。
- **在 Claude Code 里工作** → 插件。两条命令，而且已经上线。
- **团队仓库，或者任何你一年后仍在运行的东西** → 内嵌它。你不依赖的
  供应链才是不会断裂的那一条。
- **你想要 PM/UX 或扩展包编写技能** → 扩展包，叠加在上述任何一种之上。
