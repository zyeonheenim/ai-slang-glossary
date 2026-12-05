![AI 圈黑话速查手册](./screenshots/hero.png)

# AI 圈黑话速查手册

> 满屏缩写不用慌，查一下就懂。

一份写给刚踏进 AI 圈的朋友的通行词典。不堆术语黑话吓人，只把缩写拆开、用人话讲清楚：它是什么、和谁容易搞混。查不到的词，多半是某个社区自己造的。

## 在线体验

**https://ai-slang-glossary.app.workbuddy.host/?sharecode=EPNXFPDPCK**

> 链接末尾的 `sharecode` 是访问凭证，复制时请完整保留。  
> 打开就能用，不需要登录、不需要填任何 API Key。

![首页预览](./screenshots/01-home.png)

## 它能做什么

- **327 条词条、9 大场景**：大模型基础、角色扮演 / 酒馆圈、平台 / 社区 / 网站、工具与命令行、接口 / 参数 / 计费、渠道江湖与模型代号、开发 / VPS / GitHub / Skill、社区梗与避坑、文件格式与扩展名。
- **输入即查，点一下直达**：顶部搜索框打字实时出结果，点一下或按回车，页面直接滚到那个词条并高亮闪烁。支持 ↑↓ 选择、Esc 关闭。
- **词级精确搜索**：搜 `dc` 只出 Discord 系，不会把描述里碰巧带 "dc" 的词全捞出来；搜 `{{char}}` 本尊排第一。中文词、多关键词组合都能查。
- **新手扫盲 + 易混对照**：30 秒扫盲卡收录最先撞见的 12 个词；易混对照表拆开 RAG vs 微调、世界书 vs 记忆、CF（Cloudflare）vs CF（穿越火线）等双胞胎词。
- **纯静态、零依赖**：单个 HTML 文件，双击本地就能开，断网也能查。不调任何外部接口。

![搜索结果示例：输入即匹配，点击跳转高亮](./screenshots/02-search.png)

## 为什么做这个

AI 圈的语言像一座迷宫：群里一句「这张卡 first_mes 不行，预设太套壳，换个 PG 的 ver」，新人看得云里雾里。

黑话不是高墙，是地图。这本手册的底线是：**先给缩写，再给全称，最后一句人话**。热词黑话可以帮你听懂群聊，但不替你判断对错——涉及破限、密钥的那类词，只做解释，不教用法。

## 词库分类一览

| 分类 | 收了什么 |
|---|---|
| 一、大模型基础 | LLM / Token / RAG / CoT / RLHF / 幻觉 / 上下文窗口… |
| 二、角色扮演 / 酒馆圈 | IC·OOC / 角色卡字段 / `{{char}}` 等宏 / 世界书 / 预设 / Swipe / W++… |
| 三、平台 / 社区 / 网站 | DC / Discord / Chub 卡站 / HF 抱抱脸 / Civitai / OpenRouter / CF… |
| 四、工具与命令行 | cli / agy / ais / ver / pg… |
| 五、接口 / 参数 / 计费 | Temperature / Top-p / API Key / BYOK / 中转站 / 倍率… |
| 六、渠道江湖与模型代号 | 满血 / 降智 / 号池 / 一鱼两吃 / Argon / Neon / Opus / Sonnet… |
| 七、开发 / VPS / GitHub / Skill | 小鸡 / 传家宝 / CN2 GIA / fork / PR / AGENTS.md / SKILL.md… |
| 八、社区梗与避坑 | 炼丹 / 降智 / 复读 / AI 味 / 套壳 / 抽卡 / 薅羊毛… |
| 九、文件格式与扩展名 | md / Markdown / YAML / JSONL / .env / safetensors / GGUF / Q4_K_M / frontmatter… |

## 隐私与安全

- **不联网、不上传**：一个静态 HTML，词条全写死在页面里，打开后不会向任何服务器发请求。
- **不存密钥、不记录**：没有账号系统、没有输入框以外的交互数据，你搜了什么词不会被存下来。
- **本地可用**：下载 `index.html` 双击就是完整版，断网照样查。
- 带 `sharecode` 的链接是公开访问入口，不是 API Key；分享链接不会泄露任何个人信息。

## 关于这个仓库

本仓库只包含**一个 `index.html`**（手册本体）、`README.md` 和 `使用说明书.md`，不公开任何密钥或私有数据。  
想看它长什么样，直接点上面的在线体验。

---

Made for people who just want to know what the heck everyone is talking about. 🌊
