# zhangmofanhot 🪝

**拆解别人的爆款视频，变成你自己能直接拍的选题。**

一个开源的 [Claude Code](https://claude.com/claude-code) skill。给它一条博主视频的链接或逐字稿，
它帮你拆出「这条为什么火」，再**结合你自己的账号定位**，产出你能直接拿去拍的钩子模板和选题卡。

> 核心理念：**偷爆款逻辑，不偷口播原文。**
> 可复用的是钩子结构和情绪机制，不可复用的是原作者独有的人设和资源——后者用你自己的替换。

---

## 它解决什么问题

刷到别人的爆款，你看得懂它火，但不知道怎么变成自己能拍的东西。硬抄不火（因为你没有别人的人设/资源），
放弃又可惜。zhangmofanhot 补上中间这一步：把「这一条」抽象成「一类可复用套路」，再落到「**你**能拍的选题」。

对不会扒选题、不会拆爆款的创作者尤其有用——它把资深内容人的拆解思路做成了一套可复用流程。

---

## 安装

zhangmofanhot 是一个标准 Claude Code skill，把整个 `zhangmofanhot/` 文件夹放进你的 skills 目录即可：

```bash
# 用户级（所有项目可用）
git clone https://github.com/<you>/zhangmofanhot.git ~/.claude/skills/zhangmofanhot

# 或项目级（只在当前项目可用）
git clone https://github.com/<you>/zhangmofanhot.git .claude/skills/zhangmofanhot
```

装好后在 Claude Code 里直接说「帮我拆解这条视频 <链接>」就会触发。

---

## 怎么用

1. **第一次用**：它会花一分钟问你几个问题（你做什么内容、给谁看、你的独特经历），
   存成 `~/.zhangmofanhot/profile.md`。**只填一次**，之后自动复用。不想填也行，走通用模式。
2. **之后每次**：丢一个视频链接或逐字稿给它，说「拆这个」「这条为什么火」「我能不能也拍」。
3. **拿到产出**：可复用钩子模板 + 选题卡（+ 可选脚本骨架），存到 `./zhangmofanhot-output/`，能直接用。

看 [`examples/example-teardown.md`](examples/example-teardown.md) 感受完整产出。

---

## 结构

```
zhangmofanhot/
├── SKILL.md                        # 主流程（6 步）
├── references/
│   ├── hook-library.md             # 通用爆款钩子类型 + 结构模板（12 钩子 / 5 结构）
│   ├── profile-template.md         # 首次填定位的引导 + 档案格式
│   └── output-templates.md         # 钩子模板 / 选题卡 / 脚本骨架格式
├── examples/
│   └── example-teardown.md         # 一个完整拆解示例
└── README.md
```

它**完全自包含**，不依赖任何私有知识库、账号或平台账号。抓逐字稿用你环境里已有的通用工具
（YouTube 用字幕、其他平台贴逐字稿），产出落到本地文件。

---

## 隐私

你的账号定位只存在你本机的 `~/.zhangmofanhot/profile.md`，不上传任何地方。

## License

MIT。随便用、改、分发。
