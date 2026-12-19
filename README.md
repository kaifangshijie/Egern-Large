# IP 健康小组件（大组件）

大号专用：显示当前出口 IP 的健康分、AI / 流媒体检测。主数据源是 ipx.al。

**分开的两个项目（2026-12-10 拆开）：**
- **大号在这里**：`kaifangshijie/Egern-Large`，小组件叫 `IP连通状态-大组件`，当前 **v72**。
- **中号**：`kaifangshijie/Egern-Medium`，小组件叫 `IP风险`，只显示风险检测和本地/节点 IP，不在这里改。

## 文件

- `ip-health-widget.js` — 小组件脚本 (Egern generic 类型)，大号专用，当前 **v72**
- `ip-health-widget-v72.js` — v72 备份副本（和上面同一份）
- `ip-health.srmodule` — Egern 模块文件（模块名、脚本名和 widget 名都是 `IP连通状态-大组件`）
- `ip-health-v72.srmodule` — v72 模块备份副本（和上面同一份）

旧版本 v70 已移到回收站，2027-01-09 到期，之前只留 v72。

## 改名（2026-12-10 中午）

- 大号在图库里一直显示 `health`，太 generic。Candy 定名 **`IP连通状态-大组件`**（大号
  测的是 AI/流媒体通不通；中号叫 `IP风险`，配一对）。改的是模块文件里的
  脚本名和 widget 名，模块标题也改成 `IP 连通小组件`；脚本文件名还是
  `ip-health-widget.js`，脚本代码和缓存 key 不动。
- 传更新后的 `ip-health.srmodule` 到根目录替换旧的，Egern 里删掉模块
  重加一次（Egern 不会自动给已加的模块改名），桌面上的大号小组件删掉重加，
  选 `IP连通状态-大组件`。如果旧的 `health` 脚本还留在工具 → 脚本里，删掉它。

## 安装

把 `ip-health-widget.js` 传到 GitHub 仓库 `kaifangshijie/Egern-Large` 根目录，
替换掉旧的同名脚本。模块文件不用动（脚本地址没变）。传完后 Egern 里
删掉模块重加一次（或等 1 小时自动更新），桌面上的大号小组件删掉重加，
选 `IP连通状态-大组件`。

## 当前版本：v72（2026-12-12 23:02 CST）

- Muse 移到 Gemini 上面一排：AI 顺序现在是 ChatGPT、OpenAI、Claude、Anthropic、Grok、Perplexity、Poe、Muse、Gemini。
- Muse 检测加 favicon 兜底：v69 只改跟随跳转还是红，因为 Meta 会拦组件的请求（403/机器人检测），但浏览器能用。现在首页被机器人检测拦住（403 无地区字样、或 200 是验证页）、或拿不到结论时，再探 `meta.ai/favicon.ico`：域名能通 = 不是地区封锁，判绿。地区封锁（正文有 not available in your region/country）还是直接判红，不走 favicon。首页超时也从 6s 放到 10s。
- Muse 检测改成跟随跳转：meta.ai 首页会 301/302 跳转，之前 followRedirect: false，跳转被误判成 unreachable 变红，即使节点上 Meta AI 能用。改成 followRedirect: true，跟到真正页面后再按正文判断。
- ▼ 尖头和徽章之间加了 2pt 间隔：12pt 还是重叠，原因是徽章行和尖头行贴在一起（间隔 0），▼ 的顶边顶到徽章文字“佳”上；不是字号的问题，是两行没留空。现在徽章和尖头之间空 2pt，分开了。尖头还是 12pt。
- ▼ 尖头从 13pt 改回 12pt（小一号）：13pt 时尖头太大，顶到徽章文字“佳”上重叠了，还跑出徽章外面；12pt 不重叠。
- 从测试版 v65-muse14 转正：AI 检测多了第 9 个服务 Muse（直接请求
  meta.ai 首页判断，200 且正文有 Meta AI 字样判绿，403/429 判红，
  读不到正文掉回黄，不猜绿），排在 Claude 上面。
- 标题对齐：AI 标题 13pt，“流媒体”标题 11.5pt（小数点字号 iOS 支持），
  两边标题视觉上一般大。
- 底对齐：AI 行距 7、流媒体行距 20.2，左右两张卡底边齐平。
- 分数徽章下面的 ▼ 尖头改到 13pt（之前 9pt 太小，12pt 还小，14pt 又大了）。
- 正式版不带测试版的标记：模块名、脚本名和 widget 名都是 `IP连通状态-大组件`（不加 Beta），模块描述
  还是原来的标准描述（不加“测试版”和“AI 检测多了 Muse”），脚本里的
  版本显示是 `· v72`（不带 muse14），代码注释里的“测试版”字样也去掉了。
- 备份：`ip-health-widget-v72.js` 是同一份 v72 脚本副本，`ip-health-v72.srmodule` 是同一份 v72 模块副本。
- 传这个文件到根目录替换掉旧脚本，模块文件也改了名，要一起传，
  Egern 里删模块重加、桌面小组件删掉重加，选 `IP连通状态-大组件`。


> 个人留档仓库仅限个人使用，其他人不得使用！！
> Personal archive repository for personal use only. Others must not use it!!
