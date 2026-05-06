# Offhand AI · 落地页项目

> 最后更新：2026-05-05

一个静态双页站点，主页 + `/me` 数字名片，零构建、零依赖（除 Google Fonts CDN）。把整个文件夹拖进 Cloudflare Pages 就能上线。

---

## 一、项目状态

### ✅ 已完成

- [x] 选定视觉方向：**Sample 4 — Bold-confident**（白底 / 黑字 / emerald 绿 accent / Inter 800 大粗体 / 圆角 pill 按钮）
- [x] 主页 `index.html` — Hero / What we help with / How we work / Why us 比较表 / Industries / About / FAQ / Contact / Footer 全部完成
- [x] `/me` 数字名片 `me.html` — 微信 / WhatsApp / 邮件 / 电话 / 看看我们做什么 / 保存到通讯录
- [x] vCard 文件 `offhand-ai.vcf` — `FN: Offhand AI`、`TEL: +17133774398`
- [x] 共享样式 `styles.css` — 手写、不依赖 Tailwind CDN（避免 production warning）
- [x] 双语切换（EN / 中文）— 自动检测浏览器语言、localStorage 持久化、跨页同步
- [x] 移动端响应式 — 768px / 420px 两个断点；hero 字号、卡片、比较表都适配过
- [x] 移动端比较表 mobile 列头 + 行头去重；"Offhand AI →" 行作为黑色高亮
- [x] WCAG 焦点态、`prefers-reduced-motion`、QR 模态框 ESC 关闭、aria-pressed 等可访问性
- [x] 无 console errors / warnings
- [x] **去掉所有"暗示已经有客户"的措辞**（详见下方"文案决定"）
- [x] **中文版整体重写** — 不再是英文直译，按中文用户写营销话的方式重写

### ⏳ 待替换的占位符（部署时操作）

| 优先级 | 占位符 | 在哪 | 怎么替换 |
|---|---|---|---|
| 🔴 必须 | `YOUR_FORM_ID` | `index.html` 联系表单 | 注册 Formspree 拿到 form ID 替换 |
| 🔴 必须 | Cloudflare Analytics beacon | `index.html` + `me.html` 底部 `ANALYTICS:` 注释处 | Cloudflare 后台拷贝 snippet 粘贴 |
| 🔴 必须 | hello@offhandai.com 转发设置 | Cloudflare Email Routing | 不改代码，后台配 |
| 🟡 重要 | `1XXXXXXXXXX` | `index.html` + `me.html` WhatsApp 链接 | 替换成真实 WhatsApp 号（无 + 号、无空格） |
| 🟡 重要 | 微信 QR 占位灰块 | `index.html` 联系区 + `me.html` 模态框 | 保存 `wechat-qr.png` 到本目录，HTML 注释里有详细替换步骤 |
| 🟢 可选 | OG 分享图 `og.png` | 站根目录 | 1200×630 PNG，没有也能跑 |
| 🟢 可选 | favicon | HTML head 内联 SVG | 当前是黑底绿圈极简 logo |
| 🟢 可选 | `/me` 页顶部 logo 槽 | `me.html` 的 `me-logo-slot` div | 等品牌 logo 出来再放 |

---

## 二、设计 & 文案决定

### 视觉

- **风格**：Sample 4 Bold-confident（共生成 15 个样品，最终选 4 号）
- **配色**：白底 `#FFFFFF` / 黑字 `#000000` / emerald 绿 accent `#059669` / 浅灰边框 `#E5E5E5`
- **字体**：Inter 400 / 500 / 600 / 700 / 800 / 900，中文走系统 fallback（PingFang SC / 微软雅黑 / Source Han Sans SC）
- **按钮**：圆角 pill（`border-radius: 999px`）、2px 黑边、hover 翻转成 emerald 背景
- **卡片**：2px 黑边、16px 圆角、hover 时翻转成黑底白字
- **步骤号**：96px 黑色 / emerald 强调，超大 tabular-nums
- **callout 块**：黑底白字，emerald 强调词
- **比较表**：网格 2px 黑边，"Offhand AI" 列黑底反白

### 口吻 / 人称

- **用 "we / 我们"**（团队口吻），不用 "I / 我"
  - 原因：用户 Paul 之后可能和别人合作，"团队"显得有实力
  - Trade-off：失去了一些"独立工程师、直接找真人"的差异化锐度，所以在文案里强调 "no middleman / 不签长约 / 不用跟客服扯皮" 来弥补

- **/me 页面"对外联系人"是 Paul**
  - Line 1: "Paul"（加粗、居中）
  - Line 2: "Offhand AI · AI engineering team / Offhand AI · AI 工程团队"
  - vCard 的 `FN` 字段是 "Offhand AI"（公司名片，不是个人名片）

- **不放头像** — Paul 不想放照片。`/me` 页顶部留了一个空 logo 槽，以后放品牌 logo

### "不虚假宣传" 处理

用户明确表示**目前还没有真实客户**，所以已经把所有暗示过去客户的措辞都改成"能力 / 准备充分"的表述：

| 位置 | 旧（暗示有客户） | 新（说能力） |
|---|---|---|
| § Industries 标题 | "Where we've built before / 我们搭过东西的地方" | "If you run any of these, we can build for you / 你做这些生意，我们都能搭" |
| § Industries label | "Industries we know / 我们熟悉的行业" | "Who we build for / 适合的行业" |
| § About P1 | "We've built AI tools for different kinds of businesses" | "We're a small AI engineering team set up to build for different kinds of businesses — restaurants, law firms, property managers, and more" |

**没改的（因为不是客户声明）**：FAQ（政策承诺）、How we work（流程承诺）、Why us 比较表（定位）、cards 行业列表（说明谁会受益，不是谁是客户）。

### 价格 (FAQ Q6)

不写具体数字。当前措辞："看具体项目——你需要什么样的功能，我们就按那个报价，明码标价、不绕弯。API 费用始终是你自己付，直接出在你账上。第二步出方案的时候就会给你一个清清楚楚的数字，你再决定要不要做。"

### 不做的事

- ❌ Cal.com 预约按钮（用户说以后再考虑）
- ❌ 头像照片
- ❌ 客户 logo / testimonial / 案例（没有就不假装有）
- ❌ Tailwind CDN（会打 production warning，违反 §9.9 acceptance）
- ❌ 弹窗 / cookie banner / newsletter（Cloudflare Web Analytics 是 cookie-free）
- ❌ 暗色模式 v1 不做

### 默认语言

- 首次访问：读 `navigator.language`，`zh*` 的浏览器自动用中文，其他用英文
- 用户手动切换后：选择写入 `localStorage` 的 `offhand-lang` 键，下次优先用户选择
- 主页和 `/me` 共享同一个 key，跨页一致

---

## 三、中文版重写说明

第一版中文是英文直译，读着生硬。已经按"中文人写营销文案的方式"整体重写了一遍，重点：

- **不再硬翻英文排比** — "code, deployment, ongoing tuning all done by us" 不再翻成"代码我们写、部署我们做、后续我们优化"，改成"代码、部署、维护一手包办"
- **用中文口语化的动词词组** — "扯皮" / "卡脖子" / "一分钱不抽" / "明码标价、不绕弯"
- **标题改成中文人读着自然的问句 / 短句** — "聊聊你的生意——哪些活儿在重复？"、"大家最常问的几个问题。"
- **表单字段更礼貌** — "姓名" → "怎么称呼您"
- **比较表用更通俗的对比** — "高月费 / 代理加价" → "月费很贵 / 转一手赚差价"

**英文版没动一个字**。

---

## 四、文件清单

```
.
├── index.html         主页
├── me.html            /me 数字名片页
├── styles.css         共享样式（手写，不依赖任何 CDN）
├── offhand-ai.vcf     vCard，访客点 "保存到通讯录" 下载
├── README.md          本文件
├── project-spec.md    最初的需求文档（保留作历史参考）
├── mobile-index.png   主页移动端预览截图（500px 宽）
└── mobile-me.png      /me 移动端预览截图
```

> 仓库不含 `samples/`（最初探索的 15 个视觉样品方向），那只是本地的设计探索记录。

---

## 五、本地预览

**最简单**：Finder 双击 `index.html`，Mac 用默认浏览器打开。

**更准确**（推荐，让 `localStorage` 真正生效）：

```bash
cd path/to/this/folder
python3 -m http.server 8001
```

然后浏览器开 `http://localhost:8001/index.html` 和 `http://localhost:8001/me.html`。

如果 8001 已被占用，换个端口（比如 8002）就行。

**手机预览**：在同一 Wi-Fi 下，查 Mac 的局域网 IP（系统设置 → 网络），手机浏览器开 `http://你的IP:8001`。

**最准的桌面预览**：Chrome 桌面版打开页面 → `Cmd+Option+I` 开 DevTools → `Cmd+Shift+M` 切手机模式 → 顶部下拉选 iPhone 14 Pro。

---

## 六、部署到 Cloudflare Pages

1. 注册 Cloudflare 账号（如果还没）。
2. Dashboard → **Workers & Pages** → **Create application** → **Pages** → **Upload assets**。
3. 把整个 `offhand_AI` 文件夹拖进去。项目名比如 `offhand-ai-site`。无需 build command、无需 output directory（纯静态）。
4. 部署完成后，进入项目 → **Custom domains** → 添加 `offhandai.com`（和 `www.offhandai.com` 如果想要）。Cloudflare 会引导改 DNS。

---

## 七、占位符替换详细说明

### 1. Formspree（联系表单）

`index.html` 当前 form action 是 `https://formspree.io/f/YOUR_FORM_ID`。

- 注册 [formspree.io](https://formspree.io)（免费版每月 50 条够用）
- 创建一个新 form，把通知发到 `hello@offhandai.com` 或你的备用邮箱
- 拷贝 form 的 endpoint URL（形如 `https://formspree.io/f/abcd1234`）
- 在 `index.html` 里搜 `YOUR_FORM_ID`，替换成你的真实 ID
- ⚠️ 占位符没改之前，表单会**故意拒绝提交**，console 会打 warning（这是写进 JS 的安全网，避免提交到坏地址）

### 2. Cloudflare Web Analytics

主页和 `/me` 底部都有 `ANALYTICS:` 注释。

- Cloudflare Dashboard → **Analytics & Logs** → **Web Analytics** → 添加你的站
- 拷贝 beacon snippet（形如 `<script defer src="https://static.cloudflareinsights.com/beacon.min.js" data-cf-beacon='{"token": "..."}'></script>`）
- 替换两个文件里的 `ANALYTICS:` 注释
- Cloudflare Web Analytics 是 **cookie-free**，所以**不需要** cookie banner

### 3. hello@offhandai.com 邮件路由

- Cloudflare Dashboard → 你的域名（`offhandai.com`） → **Email** → **Email Routing** → 启用
- 加一个 destination address（你的真实 Gmail / 163 / iCloud），通过验证邮件激活
- 加一个 custom address：`hello@offhandai.com` → 转发到那个验证过的邮箱
- 文档：[developers.cloudflare.com/email-routing](https://developers.cloudflare.com/email-routing/)

### 4. WhatsApp 号码

`index.html` 和 `me.html` 都链接到 `https://wa.me/1XXXXXXXXXX`。

- 替换成真实 WhatsApp 号，**E.164 格式但去掉 `+`**
- 美国号示例：`17133774398`（1 + 区号 + 7 位）

### 5. 微信 QR 图

当前是占位灰块。

- 微信 → 我 → 个人信息 → 我的二维码 → 保存图片
- 保存为 `wechat-qr.png`（建议 280×280 px）放进项目根目录
- `index.html` 里搜 `wechat-qr-box`，替换成 `<img src="wechat-qr.png" alt="WeChat QR code" />`
- `me.html` 里搜 `qr-modal-img`，做同样替换

### 6. vCard（`offhand-ai.vcf`）

当前是公司名片：`FN: Offhand AI`。如果以后想改成 `Paul - Offhand AI`，直接改这个文本文件就行。

### 7. Favicon（可选）

当前是内联 SVG 极简标志（黑方块 + emerald 圆环）。等真实 logo 出来后，把两个 HTML 文件 head 里的 `<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,...">` 替换成 `<link rel="icon" href="favicon.svg" />` 并把 `favicon.svg` 放根目录。

### 8. OG 分享图（可选）

iMessage / 微信链接预览用 `https://offhandai.com/og.png`。放一个 1200×630 PNG 进根目录就行。没放也能用，预览会是纯文字。

### 9. `/me` 顶部 logo 槽（未来）

`me.html` 里有个空的 `me-logo-slot` div 预留给品牌 logo。有 logo 之后替换成：

```html
<img src="logo.svg" alt="Offhand AI" style="width:72px;height:72px;margin:0 auto 20px;display:block;" />
```

---

## 八、`/me` 在面对面销售时怎么用

1. 用任意免费 QR 生成器（如 [qrcode-monkey.com](https://www.qrcode-monkey.com/)）生成 `https://offhandai.com/me` 的 QR，存到手机相册
2. 见到客户时，手机亮出 QR 让对方扫
3. 也可以直接说："offhandai.com 斜杠 me"，三个词就记住了
4. iOS 用 Shortcuts app 把 QR 图设为主屏幕快捷方式，对话中一键打开

---

## 九、之后想改样式怎么办

所有视觉改动走 `styles.css`。手写的，**没有 build step**。改 → 存 → 浏览器刷新就生效。如果要改某个具体元素，README 告诉 AI 助手"在 styles.css 里改 `.card-num` 的字号"这种就行。

---

## 十、验收清单

- [x] 浏览器 devtools 无 console errors / warnings
- [x] 移动端 375 ~ 420px 不溢出、不出现横向滚动
- [x] 桌面 1440px 不变形
- [x] 语言切换跨页持久（`offhand-lang` localStorage）
- [x] 表单在 Formspree ID 还是占位时主动拒绝提交（避免提交坏地址）
- [x] vCard 在 iOS / 安卓通讯录里能正常打开（`FN` / `ORG` / `TEL` / `URL` 字段齐全）
- [x] `/me` 微信 QR 模态框：Esc 关、点蒙层关、焦点恢复
- [x] FAQ 是原生 `<details>` / `<summary>`，不依赖 JS
- [x] 全站没有任何"暗示已有客户"的措辞
- [ ] Lighthouse 90+ — 部署到 CF Pages 后真测一次（本地 file:// 不准）
- [ ] 真机测试 iOS Safari / 安卓 Chrome — 部署后跑一遍

---

## 十一、技术栈说明

- **零构建**：纯 HTML + CSS + 原生 JS。没有 npm、没有 webpack、没有 Tailwind CDN
- **唯一外部依赖**：Google Fonts CDN（Inter 字体）
- **样式**：手写 540 行 `styles.css`，含主题变量、响应式断点、可访问性
- **JS**：每个 HTML 内联，约 50-80 行，原生 vanilla
- **部署目标**：Cloudflare Pages（免费版即可）
- **域名**：offhandai.com（已购）

