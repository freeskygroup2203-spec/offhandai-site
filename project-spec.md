# Offhand AI — Landing Page Build Spec

> This is a spec document for an AI coding assistant (e.g. Claude Code) to build a bilingual (English / Simplified Chinese) single-page marketing website for a small AI automation consultancy called **Offhand AI**. Read this entire file before starting. Ask clarifying questions only if something is genuinely ambiguous — otherwise use your best judgment and ship.

---

## 1. Project Overview

### 1.1 What the business does
Offhand AI is a one-person AI automation service. The founder is a software engineer who personally builds and deploys AI workflows for small and medium-sized businesses (SMBs). Unlike SaaS vendors or resellers, the founder writes the code, does the integration, and owns ongoing optimization. Clients hold their own API accounts (OpenAI, Twilio, ElevenLabs, etc.) and pay API costs directly — Offhand AI charges a separate monthly service fee for the AI logic, prompts, and maintenance.

Target customers: restaurants, nail salons, property management companies, real-estate agents, immigration law firms, accounting firms, and similar SMBs. Based in Houston, TX, but serves remote clients too.

### 1.2 Goals of this website
1. **Credibility prop** — when the founder talks to a warm lead or door-to-door prospect, they can send this link and the lead sees a real, professional operation.
2. **Self-serve explainer** — the site should answer the common questions a prospect would ask before a follow-up meeting (what do you do, how does it work, how much, why trust you).
3. **Low-commitment conversion** — no aggressive "book a demo" funnel. Just multiple easy ways to start a conversation (WeChat, WhatsApp, email, phone, simple form).

### 1.3 Positioning
- **Primary impression**: an independent, hands-on AI engineer. Not a sales agency, not a reseller.
- **Tone**: confident but not salesy. Technical but not jargon-heavy. Grounded, plain-spoken, practical.
- **NOT this**: flashy "we'll 10x your business with AI!" marketing. No stock photos of diverse people pointing at laptops. No vague "synergy" language.
- **Think of the vibe as**: Linear, Basecamp, Pinboard, or Plain.com — quietly confident indie software brand.

---

## 2. Brand Identity

### 2.1 Name
- **English**: Offhand AI
- **Chinese**: 顺手 AI (used in the Chinese-language version of the site)

### 2.2 Tagline / one-liner
- **English**: *Independent AI engineer. I build automations that take the repetitive work off small businesses' hands — code, deployment, and ongoing tuning, all done by me.*
- **Chinese**: *独立 AI 工程师。帮中小企业把重复工作交给机器——代码我写、部署我做、后续我优化。*

(Feel free to tighten these for the hero section. Keep the meaning.)

### 2.3 Why the name "Offhand"
"Offhand" in English means "done casually, without effort, in passing." The product promise is: *AI handles the repetitive stuff offhand, so the owner doesn't have to think about it.* Don't explain the name on the site — let it breathe.

### 2.4 Visual style
- **Typography**: Clean sans-serif. Use **Inter** (via Google Fonts CDN) for the primary font. For Chinese text, fall back to system Chinese sans-serif stack (see CSS below).
- **Colors**:
  - Background: near-white with a warm tint — `#FAFAF7` or similar
  - Text primary: near-black — `#111111`
  - Text secondary / muted: `#555555`
  - Accent / links / CTA: a single accent color. Use a **muted deep teal** — `#0F766E` (Tailwind teal-700). No gradients, no neon.
  - Borders / dividers: very light gray — `#E5E5E0`
- **Layout**: generous whitespace. Max content width around 680–760px for text sections, 960–1080px for the full page container. Long single-column scroll.
- **No**: stock photos, decorative illustrations, AI-generated hero images, 3D gradients, glassmorphism, floating orbs, "AI circuit board" aesthetics. This is an engineer's site, not a pitch deck.
- **Icons**: use inline SVG for the handful of icons needed (3 section icons + social). Keep them simple, 1.5px stroke, monochrome using the accent color. Do NOT use emoji as section icons in the final design (emoji are OK in body text if natural).

---

## 3. Technical Requirements

### 3.1 Stack
- **Single static HTML file**: `index.html`
- **CSS**: Tailwind CSS via CDN (`<script src="https://cdn.tailwindcss.com"></script>`). No build step.
- **JavaScript**: inline, vanilla JS. No frameworks, no bundler.
- **Fonts**: Google Fonts CDN for Inter.
- **Total dependencies**: Tailwind CDN + Google Fonts. That's it.

### 3.2 Hosting target
- **Cloudflare Pages** (free tier). The output should be a single `index.html` that can be dragged into a Cloudflare Pages project, or committed to a GitHub repo connected to Pages.
- **Domain**: offhandai.com (already purchased)

### 3.3 Performance / SEO basics
- Include proper `<title>`, `<meta name="description">`, Open Graph tags (`og:title`, `og:description`, `og:image`, `og:url`), and Twitter card tags.
- Favicon: include a simple inline SVG favicon or a placeholder `<link>` — note in a comment that the founder will provide a real favicon later.
- The `<html>` `lang` attribute should be set dynamically via JS when language switches (default `en`).
- Page must be fully responsive. Mobile-first. Test mental-model at 375px width (iPhone SE) and 768px (tablet).
- Page must score well on Lighthouse without effort — i.e. don't load unnecessary assets.

### 3.4 Bilingual implementation
- Language toggle button in the top-right of the header. Two states: **EN** / **中文**.
- Default language: English.
- Implementation approach: **data-attribute driven**. Every text element that has bilingual content gets `data-en="..."` and `data-zh="..."`. JS reads the current language and swaps `textContent` (or `innerHTML` for spans with formatting).
- Persist the user's choice in `localStorage` under key `offhand-lang`.
- Important: since `localStorage` persistence is used here (on a real deployed site, not inside a Claude artifact), this is fine. But the JS should gracefully handle `localStorage` being unavailable (wrap in try/catch).

### 3.5 Contact form
- Use **Formspree** free tier. The `<form action>` should point to a placeholder like `https://formspree.io/f/YOUR_FORM_ID` with a clear HTML comment above telling the founder to replace `YOUR_FORM_ID` after creating a free Formspree account.
- Form fields:
  - Name (required)
  - Email (required)
  - Industry (optional, dropdown: Restaurant / Nail Salon / Property Management / Real Estate / Law Firm / Accounting / Other)
  - Message (required, textarea)
- Client-side validation: just HTML5 `required` attributes, nothing fancy.
- Success state: redirect to a simple `thanks.html` page OR use Formspree's AJAX pattern to show an inline "Thanks, I'll get back to you within 24 hours" message. Pick whichever is simpler — I lean toward the inline success message.

### 3.6 Analytics
- **Cloudflare Web Analytics**: include a placeholder `<script>` tag at the bottom of `<body>` with an HTML comment telling the founder to paste in their Cloudflare Analytics beacon after deploying. Do NOT add Google Analytics.

---

## 4. Page Structure

Single long-scroll page. Sections in this order:

### 4.1 Header (sticky)
- Left: wordmark "Offhand AI" in Inter 600 weight. No logo image needed — the wordmark IS the logo for now.
- Right: language toggle (EN / 中文) and a small "Contact" link that smooth-scrolls to the contact section.
- Sticky on scroll with a subtle bottom border when scrolled past top.

### 4.2 Hero
- Large headline (the tagline from 2.2).
- Sub-headline (1–2 sentences expanding on the positioning).
- Two CTAs side by side:
  - Primary: "Get in touch" (scrolls to contact section)
  - Secondary: "See how it works" (scrolls to the "How I work" section)
- No hero image. Just text on background. The restraint IS the design.

### 4.3 "What I help with" / 我帮你解决什么
Three problem/solution cards. Each card has:
- A small SVG icon (see 2.4)
- A short headline (the problem)
- 1–2 sentences (the solution)
- A line of example industries in muted text

**Card 1 — Phone overflow**
- EN headline: *Phone calls you can't keep up with*
- EN body: *An AI receptionist that answers, books appointments, and routes urgent calls to you. Works 24/7.*
- Examples: Restaurants, nail salons, law firms
- ZH headline: *电话接不过来*
- ZH body: *AI 接听员帮你接电话、预约、紧急情况转人工，24 小时在线。*
- ZH examples: 餐厅、美甲店、律所

**Card 2 — Repetitive paperwork**
- EN headline: *The same forms, every day*
- EN body: *Speak once. AI transcribes, structures, and fills out your industry-specific documents — inspection reports, client intake forms, showing notes.*
- Examples: Property management, real estate, inspections
- ZH headline: *每天重复填表和整理*
- ZH body: *说一次就行，AI 转写整理后自动生成行业专用文档——验房报告、客户表格、带看记录都可以。*
- ZH examples: 物业管理、地产经纪、验房

**Card 3 — Information scattered everywhere**
- EN headline: *Customer info scattered across channels*
- EN body: *Pull WeChat, SMS, email, and voicemail into one organized back office. Search everything in one place.*
- Examples: Immigration law firms, accounting, small agencies
- ZH headline: *客户信息散落在各种渠道*
- ZH body: *微信、短信、邮件、语音信箱自动汇总到一个后台，统一搜索查询。*
- ZH examples: 移民律所、会计事务所、小型工作室

### 4.4 "How I work" / 我是怎么做的
This is the credibility-critical section. Four numbered steps, presented as a vertical list with big numerals on the left.

**Step 1**
- EN: *Free 30-minute consultation — onsite or video. We look at your actual workflow together.*
- ZH: *免费 30 分钟咨询，上门或视频均可。一起看你的实际工作流程。*

**Step 2**
- EN: *You get a specific proposal: which APIs, what the workflow does, what the monthly API cost will roughly be, what my service fee is.*
- ZH: *给你一份具体方案：用哪些 API、做成什么效果、每月 API 成本大概多少、我的服务费多少。*

**Step 3**
- EN: *You open your own accounts with OpenAI / Twilio / ElevenLabs. The API bill goes directly to you — I don't mark it up.*
- ZH: *你自己开 OpenAI / Twilio / ElevenLabs 账号，账单直接到你手上——我不从中加价。*

**Step 4**
- EN: *I build, deploy, and maintain the AI logic. Fixed monthly fee. Something breaks or needs tuning — you call me, not a support email.*
- ZH: *我负责搭建、部署和维护 AI 逻辑，月费固定。出问题或要调整——直接找我本人，不用发邮件给客服。*

After the four steps, add a short emphasized line (use the accent color or a subtle callout box):
- EN: *The point: you own the infrastructure. I own the expertise. No lock-in.*
- ZH: *简单说：基础设施你拥有，专业能力我提供。不绑架你。*

### 4.5 "Why me, not a SaaS tool or an agency" / 为什么找我
Three-column comparison. Make this work on mobile by stacking vertically (each column becomes a row with its own heading).

Columns/rows:
| | Generic SaaS | Local agency / reseller | **Offhand AI** |
|---|---|---|---|
| Pricing | High monthly fees | Marked-up resale | You pay API cost + my service fee |
| Customization | Limited | Limited | Built around your specific workflow |
| Who do you call? | Support email | The upstream vendor | Me, directly |
| Industry fit | Generic | Generic | Tailored to your industry's forms and language |

Make the "Offhand AI" column visually highlighted (accent border, slightly darker background, or bolder text).

### 4.6 "Industries I know" / 我熟悉的行业
A simple tag cloud or grid of industry pills. No descriptions, just a clean visual list. On hover (desktop) or tap (mobile), each pill can optionally reveal a one-line example use case, but this is **optional polish** — feel free to skip if it complicates things. If skipping, just show the pills.

Industries:
- Restaurants (small buffets, dine-in) / 餐饮（自助、堂食）
- Nail salons & beauty / 美甲美容
- Property management / 物业管理
- Real estate agents / 地产经纪
- Immigration law firms / 移民律所
- Accounting firms / 会计事务所
- Pet shops & aquariums / 宠物店、观赏鱼店
- Beauty schools & training / 美容学校、培训机构

Add a line below the grid:
- EN: *Your industry not listed? The underlying pattern is the same. Let's talk.*
- ZH: *你的行业没在上面？底层逻辑都一样，聊聊就知道合不合适。*

### 4.7 About
Two short paragraphs. First-person.

**Paragraph 1 (background — kept deliberately general for now; founder will update later)**:
- EN: *I'm a software engineer with years of experience building products, including hands-on work with modern AI APIs. I'm not a salesperson and I'm not a reseller — I write the code, configure the integrations, and own the outcome.*
- ZH: *我是一名软件工程师，多年产品开发经验，也深度使用过各类 AI API。我不是销售，也不是代理——代码我写、集成我配、结果我负责。*

**Paragraph 2 (why this business)**:
- EN: *I kept seeing small business owners drowning in repetitive work — the same phone calls, the same forms, the same data entry — while the tools to automate most of it have been sitting there, commoditized, for a year or two. The gap isn't technology. It's someone willing to sit down with a specific business, understand its actual workflow, and build the thing. That's what I do.*
- ZH: *我一直看到小生意主被重复劳动拖住——重复的电话、重复的表格、重复的数据录入——而能自动化这些工作的工具其实早就成熟了。缺的不是技术，缺的是有人愿意坐下来，搞清楚你的具体业务，然后把东西搭出来。这就是我做的事。*

**Portrait photo**: add a placeholder `<div>` for a headshot with an HTML comment telling the founder to replace it. Size it appropriately (circular or square crop, about 160px). If the founder hasn't provided a photo yet, the placeholder should be a neutral gray circle with the initials "OH" in the accent color.

### 4.8 FAQ
Use a simple `<details>` / `<summary>` accordion. Five to seven items. Keep answers short — 2–3 sentences max.

Questions (EN / ZH pairs):

**1.**
- Q EN: *Can you guarantee the results?*
- A EN: *No one can guarantee outcomes in a business you know better than I do. What I guarantee is transparency — you'll see exactly what the system does, what it costs, and you can stop anytime.*
- Q ZH: *你能保证效果吗？*
- A ZH: *没人能保证你自己业务的结果——你比我更懂你的生意。我能保证的是透明：系统做什么、花多少钱，你都看得到，随时可以停。*

**2.**
- Q EN: *Is my data safe?*
- A EN: *Your data lives in your own API accounts (OpenAI, Twilio, etc.) — I never hold it. You can revoke my access anytime from your own dashboard.*
- Q ZH: *我的数据安全吗？*
- A ZH: *你的数据在你自己的 API 账号里（OpenAI、Twilio 等等）——我不经手。你随时可以在自己的后台撤销我的访问权限。*

**3.**
- Q EN: *What if I want to stop?*
- A EN: *Cancel the monthly service fee and you keep the integrations running on your own API accounts. No contract lock-in. I'll hand you documentation on how everything is wired up.*
- Q ZH: *如果我想停掉怎么办？*
- A ZH: *停掉月服务费，系统在你自己的 API 账号上继续跑，没有合同绑定。我会把整套东西的文档交给你。*

**4.**
- Q EN: *I'm not technical. Can I manage this myself later?*
- A EN: *The client-facing parts — what the AI says, when it triggers, where results go — are configured to your business. For deeper changes you'd want me or another engineer. But day-to-day, you just use it.*
- Q ZH: *我不懂技术，以后我自己能管吗？*
- A ZH: *对外的部分——AI 说什么、什么时候触发、结果发到哪——是按你的业务配好的，日常你直接用就行。要做大的改动才需要我或者另一个工程师。*

**5.**
- Q EN: *Why do I open the API accounts, not you?*
- A EN: *Two reasons. One: no middleman markup — you pay actual cost. Two: you own the accounts, the data, and the integrations. If we ever stop working together, nothing is held hostage.*
- Q ZH: *为什么让我自己开 API 账号？*
- A ZH: *两个原因。一、没有中间商加价，你付实际成本。二、账号、数据、集成都是你的，哪天我们不合作了，也不会被卡住。*

**6.**
- Q EN: *How much does it cost?*
- A EN: *Depends on scope, but a typical setup involves a one-time implementation fee plus a monthly service fee starting from a few hundred dollars. API usage costs are separate and billed directly to you, usually in the low-to-mid two digits per month for most SMB use cases.*
- Q ZH: *大概多少钱？*
- A ZH: *看具体项目。典型配置是一次性实施费 + 月服务费（几百美元起）。API 使用费另算，直接出在你自己账上，大部分 SMB 场景每月也就几十美元。*

**7.**
- Q EN: *Are you local to Houston?*
- A EN: *Based in Houston, TX. Onsite visits work for local clients; everything else I do remotely, and that works fine for most projects.*
- Q ZH: *你在 Houston 吗？*
- A ZH: *本人在 Houston。本地客户可以上门，其他都可以远程——大多数项目远程完全没问题。*

### 4.9 Contact
Give prospects multiple channels. Layout as a 2-column section on desktop (form on left, contact info on right), stacked on mobile.

**Left column — Form** (see 3.5)

**Right column — direct channels**
- Email: `hello@offhandai.com` (with HTML comment: *set up Cloudflare Email Routing to forward this to the founder's real inbox*)
- WeChat: QR code placeholder — a gray square with text "WeChat QR" and an HTML comment to replace with actual QR PNG later
- WhatsApp: placeholder `https://wa.me/1XXXXXXXXXX` with HTML comment to replace with real number
- Phone: placeholder `+1 (XXX) XXX-XXXX` with HTML comment to replace

Include a short note above the form:
- EN: *Tell me a bit about your business. I'll get back to you within one business day.*
- ZH: *简单说说你的生意情况，我会在一个工作日内回复。*

### 4.10 Footer
Minimal. Single line, centered, small muted text:
- `© 2026 Offhand AI · offhandai.com`
- A small "Back to top" link on the right.

No social links unless the founder provides them (and they haven't).

---

## 5. Copy Style Rules

Apply these to all English copy. Mirror in Chinese where natural.

1. **First person singular ("I")** throughout. This is a one-person operation — own it. Don't say "we" or "our team."
2. **Short sentences**. If a sentence runs over two lines on desktop, break it.
3. **Concrete nouns over abstract ones**. "Phone calls" not "customer touchpoints." "Forms" not "documentation workflows."
4. **No hype words**. Avoid: "revolutionize," "cutting-edge," "game-changing," "synergy," "leverage" (as verb), "empower," "unlock."
5. **No emoji in headlines or CTAs.** Emoji are fine in body text if they feel natural (Chinese copy tolerates them more).
6. **Numbers are more credible than adjectives.** "30-minute consultation" > "quick chat." "24 hours" > "fast response."
7. **Don't oversell the AI.** Phrase it as a tool that handles repetitive work, not as a transformation of the business.

---

## 6. Language Toggle — Implementation Details

Pseudocode:

```js
const STORAGE_KEY = 'offhand-lang';
let currentLang = 'en';

try {
  const saved = localStorage.getItem(STORAGE_KEY);
  if (saved === 'zh' || saved === 'en') currentLang = saved;
} catch (e) { /* localStorage unavailable, use default */ }

function applyLang(lang) {
  currentLang = lang;
  document.documentElement.lang = lang === 'zh' ? 'zh-CN' : 'en';
  document.querySelectorAll('[data-en]').forEach(el => {
    const text = el.getAttribute(`data-${lang}`);
    if (text !== null) el.textContent = text;
  });
  // Update toggle button state
  document.querySelectorAll('[data-lang-btn]').forEach(btn => {
    btn.classList.toggle('active', btn.dataset.langBtn === lang);
  });
  try { localStorage.setItem(STORAGE_KEY, lang); } catch (e) {}
}

document.addEventListener('DOMContentLoaded', () => {
  applyLang(currentLang);
  document.querySelectorAll('[data-lang-btn]').forEach(btn => {
    btn.addEventListener('click', () => applyLang(btn.dataset.langBtn));
  });
});
```

Note: for elements where you need to swap `innerHTML` (e.g., text containing `<strong>` or `<br>`), use `data-en-html` / `data-zh-html` instead and swap `innerHTML`. Keep the markdown/HTML minimal though — 95%+ of text should be plain.

**CSS font stack** for Chinese support:
```css
html[lang="zh-CN"] body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Source Han Sans SC', 'Noto Sans CJK SC', sans-serif;
}
```

---

## 7. Deliverables

1. `index.html` — the main landing page, complete, standalone, self-contained.
2. `me.html` — a compact "contact card" / link-in-bio page (see section 11 for full spec). Lives at `offhandai.com/me` after deployment.
3. Inline HTML comments above every placeholder (Formspree form ID, Cloudflare Analytics script, photo, WeChat QR, phone, WhatsApp) telling the founder exactly what to replace and how.
4. A short `README.md` in the same folder explaining:
   - How to deploy to Cloudflare Pages (3–5 bullet points)
   - How to set up Cloudflare Email Routing for `hello@offhandai.com` (3 bullets + link to Cloudflare docs)
   - How to get a Formspree form ID (2 bullets)
   - How to get the Cloudflare Web Analytics beacon (2 bullets)
   - How the `/me` page works and how to link to it (see section 11)
   - Where to paste the WeChat QR image, phone number, WhatsApp number, and the founder's photo

That's it. No build system, no package.json, no framework.

---

## 8. Out of Scope (do NOT build)

- A blog or CMS.
- Client testimonials (there are no clients yet — don't fabricate them).
- Fake case studies or fake company logos in a "trusted by" section. Do NOT add this.
- A pricing page with specific dollar amounts. Pricing is discussed in the FAQ in general terms only.
- A separate Chinese-only page. The toggle handles everything on one page.
- Multi-page navigation. Single page, anchor links only.
- Dark mode. Nice-to-have but skip for v1.
- Animations beyond basic smooth-scroll and maybe a subtle fade-in on scroll. Do NOT add parallax, typing effects, counter animations, or hero video backgrounds.

---

## 9. Acceptance Criteria

The site is done when:

1. Opening `index.html` locally renders the full page in both English and Chinese with working toggle.
2. Opening `me.html` locally renders the contact card page in both languages, respecting the same language preference as `index.html`.
3. Form validates and (with a real Formspree ID) successfully submits.
4. All placeholder sections have clear HTML comments indicating what to replace.
5. The page looks good on a 375px-wide mobile viewport AND a 1440px-wide desktop viewport. No horizontal scroll on mobile.
6. The `/me` page meets its own acceptance criteria in section 11.8.
7. The `offhand-ai.vcf` file parses correctly when tapped on iOS and Android.
8. Lighthouse score is 90+ on Performance, Accessibility, Best Practices, SEO for both `index.html` and `me.html` (run against the deployed Cloudflare Pages version, not file://).
9. No console errors or warnings in the browser devtools on either page.
10. Switching language persists across reloads and across pages.
11. The overall aesthetic matches the "quietly confident indie software brand" vibe described in 2.4 — if it looks like a generic marketing template or a crypto startup, it's wrong.

---

## 10. Questions the AI assistant may have

If any of these come up during the build, use these defaults:

- **"Should I add more sections?"** No. Stick to the sections above.
- **"The hero looks empty without a visual."** Good. Whitespace is the visual. Do not add an illustration.
- **"Should I add a newsletter signup?"** No.
- **"Should I add a cookie banner?"** No — Cloudflare Web Analytics is cookie-free, no consent needed.
- **"The client wants a chatbot widget."** Not in v1. Ignore.
- **"Can I use a UI component library?"** No. Plain HTML + Tailwind utility classes only.

---

## 11. The `/me` Page — Digital Contact Card

This is a second page on the same site, living at `offhandai.com/me` (file: `me.html`). It replaces the function of a paper business card.

### 11.1 Purpose
When the founder meets someone in person (door-to-door sales, networking, a friend of a friend), they tell the prospect: *"Offhand-ai.com slash me — everything's there."* The prospect opens it and sees every way to reach the founder, in one clean screen, with no scrolling required on mobile.

This page is optimized for a **30-second glance on a phone**. It is NOT a marketing page. It has no pitch copy, no FAQ, no hero tagline. It is a concentrated contact card with one job: make it as easy as possible for someone to pick a channel and start a conversation.

### 11.2 Design principles
- **Single viewport on mobile.** The entire page should fit (or nearly fit) on a 375×812 iPhone screen without scrolling. If scrolling is needed, keep it to one short swipe.
- **Big tap targets.** Every contact method is a full-width (or near full-width) button, at least 56px tall, with generous padding.
- **Vertical stack.** One column, centered, max-width around 400–440px on desktop (so it still looks intentional on a laptop, not awkwardly wide).
- **Same color palette, typography, and overall feel as `index.html`.** This page is part of the Offhand AI brand, not a separate aesthetic.
- **No header nav, no footer.** Just the content. Minimal chrome.

### 11.3 Page structure

Top to bottom:

1. **Avatar** — circular headshot, 96px diameter, centered. Same placeholder convention as the About section on the main site (gray circle with "OH" initials in accent color if no photo provided). HTML comment telling founder to swap in real photo.

2. **Name + role** — two lines, centered:
   - Line 1 (larger, bold): *Founder's name* — placeholder: `Your Name` with an HTML comment.
   - Line 2 (smaller, muted): *Offhand AI · Independent AI engineer* (EN) / *Offhand AI · 独立 AI 工程师* (ZH)

3. **One-line positioning** — centered, short, 1 sentence:
   - EN: *I build AI automations that take repetitive work off small businesses' hands.*
   - ZH: *帮中小企业把重复工作交给机器的 AI 工程师。*

4. **Language toggle** — same EN/中文 toggle as the main site, small, positioned top-right of the page (absolute positioning or at the very top in a subtle way). Persists via the same `localStorage` key `offhand-lang`, so if they switched language on the main site, `/me` respects that.

5. **Contact buttons** — vertical stack, each a full-width button with an inline SVG icon on the left and text on the right. In this order:

   - **WeChat** — button text: *Add me on WeChat* (EN) / *加我微信* (ZH). On tap/click, opens a modal overlay showing the WeChat QR code image fullscreen (dark backdrop, centered QR, tap anywhere to close). HTML comment inside the modal for founder to swap in the real QR PNG.

   - **WhatsApp** — button text: *Message on WhatsApp* (EN) / *WhatsApp 联系* (ZH). Links to `https://wa.me/1XXXXXXXXXX?text=Hi%20from%20offhandai.com` — prefill a short greeting. HTML comment to replace number.

   - **Email** — button text: *Email me* (EN) / *发邮件* (ZH). Links to `mailto:hello@offhandai.com`.

   - **Phone** — button text: *Call me* (EN) / *打电话* (ZH). Links to `tel:+1XXXXXXXXXX`. HTML comment to replace number.

   - **Book a 30-min chat** — button text: *Book a 30-min chat* (EN) / *预约 30 分钟咨询* (ZH). Links to a Calendly / Cal.com placeholder URL (`https://cal.com/YOUR_HANDLE`). HTML comment: *Optional — the founder can sign up for a free Cal.com account and paste their link here, or delete this button entirely if they don't want scheduled meetings.*

   - **See my work** — button text: *See my work* (EN) / *了解更多* (ZH). Links to `/` (the main landing page). This is visually styled as a **secondary/tertiary button** (outlined or lower-emphasis) so it doesn't compete with the direct contact methods above.

6. **Save contact** — a smaller link/button at the bottom:
   - EN: *Save to contacts* / ZH: *保存到通讯录*
   - Links to `offhand-ai.vcf` — a static vCard file also delivered as part of this project. See 11.5.

7. **Footer line** — very small, muted, centered:
   - `offhandai.com`

That's the whole page.

### 11.4 Button design details

- Primary buttons (WeChat, WhatsApp, Email, Phone, Book a chat) share the same style: white background, 1px border in `#E5E5E0`, rounded corners (~12px), generous vertical padding (~16px), text left-aligned with icon. On hover, the border color shifts to the accent teal and background gets a very subtle teal-tinted fill (`#F0FDFA` or similar).
- Secondary button ("See my work"): same shape but even lighter — muted text, no background change on hover, just underline.
- Icons: inline SVG, monochrome, matching the accent color. Keep them simple — use generic icons (chat bubble for WeChat, phone icon for WhatsApp is fine if a distinct WhatsApp icon is hard; envelope for email; phone for call; calendar for booking; arrow-right for "See my work").

### 11.5 vCard file (`offhand-ai.vcf`)

Deliver a static `.vcf` file with the following content (with clear comments in the spec note telling the founder to edit the placeholder fields):

```
BEGIN:VCARD
VERSION:3.0
FN:Your Name
ORG:Offhand AI
TITLE:Independent AI Engineer
EMAIL;TYPE=INTERNET:hello@offhandai.com
TEL;TYPE=CELL:+1XXXXXXXXXX
URL:https://offhandai.com
NOTE:AI automations for small businesses. offhandai.com/me
END:VCARD
```

When someone taps "Save to contacts" from the `/me` page, their phone should recognize this as a contact file and prompt to save — works on both iOS and Android.

### 11.6 QR code for the founder's own use (NOT on the page — just documented in README)

In the `README.md`, include a short section titled *"How to use /me in person"* with these bullets:

- *Generate a QR code of `https://offhandai.com/me` using any free QR generator (e.g., qrcode-monkey.com). Save the PNG to your phone's photos.*
- *When you meet someone, show them the QR code on your phone screen and have them scan it — they'll open the page instantly.*
- *Alternately, say it out loud: "offhandai.com slash me" — easy to remember, easy to spell.*
- *You can also add a home screen shortcut on your own phone pointing to this QR image, for one-tap access during conversations.*

### 11.7 `/me` page — what NOT to include

- No pitch copy, no "why choose me," no comparison tables, no FAQ. This is not a marketing page.
- No form. If they want to write a longer message, they use email.
- No social media icons (the founder doesn't have a public presence to link to).
- No analytics beyond what Cloudflare Web Analytics auto-tracks site-wide.
- No cookie banner, no consent modal, no newsletter popup, no exit-intent popup. Absolutely nothing that interrupts.

### 11.8 Acceptance criteria for `/me`

1. Entire page (down to the "See my work" button) fits in one 375×812 viewport without scrolling, or requires at most one short scroll.
2. Each contact method works: WeChat QR modal opens and closes cleanly; WhatsApp opens the app with pre-filled greeting; email launches mail client; phone dials; booking link opens in new tab.
3. Language toggle works and syncs with the main site (shared `localStorage` key).
4. vCard file downloads and imports cleanly on iOS Contacts and Android Contacts.
5. Visual style is consistent with `index.html` — same fonts, same colors, same border radius language.

---

End of spec.
