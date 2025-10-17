# 🧠 VulnLab-Journey

> My journey through various CTFs and vulnerable labs — from TryHackMe to VulnHub, recording every root I gain and every lesson I learn.
>
> 我在各种靶场中的通关记录，从 TryHackMe 到 VulnHub，记录每一次提权与成长。

------



------

## 仓库简介（Repository Description）

**VulnLab-Journey** — A collection of writeups, screenshots, exploit scripts and notes documenting my practice in different vulnerable labs and CTF challenges.

**仓库简介（中文）**：记录作者在各种靶场（TryHackMe / HackTheBox / VulnHub / 自建靶场）中的练习过程、复现步骤、提权路径及复盘心得。

------

## 🔖 目标（Goals）

- 用清晰的 writeup 帮助自己复盘与沉淀
- 把常见漏洞利用模式整理成可复用的脚本与笔记
- 提供给初学者可参考的学习路径与练习清单

------

## 📁 推荐目录结构（Suggested Structure）

```
VulnLab-Journey/
├── README.md
├── assets/
│   ├── banner.png
│   └── screenshots/
├── writeups/
│   ├── TryHackMe/
│   │   └── room-name.md
│   ├── VulnHub/
│   │   └── machine-name.md
│   ├── HackTheBox/
│   │   └── challenge-name.md
│   └── Other/
├── scripts/
│   └── exploit-scripts/
├── lab-environments/
│   └── notes-and-configs/
└── CONTRIBUTING.md
```

------

## ✍️ Writeup 模板（每个靶场的 markdown 模板）

在 `writeups/...` 下你可以使用如下模板开始：

```markdown
# <平台> - <靶场名>  

- 平台：TryHackMe / VulnHub / HackTheBox / 自建
- 难度：Easy / Medium / Hard
- 目标 IP / 链接：
- 时间：YYYY-MM-DD

## ✨ 简介
一句话描述这个靶场和核心漏洞点。

## 🧭 环境
说明使用的靶场环境、端口、操作系统、是否联网等。

## 🔎 枚举
列出枚举命令和发现的重要信息（nmap / gobuster / smbclient 等）。

## ⚔️ 利用流程
分步骤写出利用链（步骤 + 命令 + 截图）。

## 🔐 提权（Privilege Escalation）
说明如何从低权限得到 root 或 SYSTEM，列出用到的工具（LinPEAS / WinPEAS / 手工提权）。

## 🧾 Exploit 脚本
把可复用的脚本贴进来，或放到 `scripts/exploit-scripts/` 并链接。

## ✅ 总结与教训
学到了什么？如果重做会怎么不同？

## 📎 参考与致谢
参考链接与灵感来源。
```

------

## 🛠️ 常用工具（Tools & Tips）

- 枚举：`nmap`, `masscan`, `gobuster`, `ffuf`
- Web：`Burp Suite`, `sqlmap`, `wfuzz`
- Exploitation：`Metasploit`, `pwntools`, `msfvenom`
- 提权：`LinPEAS`, `WinPEAS`, `GTFOBins`, `sudo -l`
- 辅助：`jq`, `grep`, `awk`, `sed`, `nc`, `socat`

------

## 📸 Assets / Banner

如果你想要一个简单的 banner：

- 临时占位：把 `assets/banner.png` 放一张你喜欢的图片或截图
- 在线生成：可以用 Canva、Figma 或者直接在 Shields / Badges 组合生成小徽章

示例（本地 banner 占位）：

```markdown
![VulnLab-Journey Banner](assets/banner.png)
```

------

## 🧾 LICENSE & Disclaimer

本项目仅供学习与研究，禁止用于任何未经授权的入侵行为。作者不对恶意使用承担责任。

建议 LICENSE 使用 `CC BY-NC-SA 4.0`（学术/共享优先）或 `MIT`（若包含脚本并希望他人复用）。

------

## 🤝 Contribution

欢迎 PR：

- 新增 writeup → 放 `writeups/<platform>/`，并在对应目录下新增 markdown
- 改写模板 → 提交 PR 修改 `README.md` 或 `CONTRIBUTING.md`

你可以添加一个 `CONTRIBUTING.md` 指南，说明写作规范、截图大小、敏感信息处理规则等。

------

## 🧾 示例 ISSUE 模板（简略）

- 标题：[Writeup] <平台> - <靶场名>
- 描述：简要说明要提交的 writeup 内容与作者

------

## 联系 / About me

作者：hxd
 方向：漏洞利用、渗透测试、GPU 加速研究

------

