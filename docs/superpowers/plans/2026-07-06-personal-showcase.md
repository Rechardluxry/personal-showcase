# Personal Showcase Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a local static personal showcase website that presents Lu Xuran as sincere, upward-looking, technically capable, and active in life.

**Architecture:** The site is a static single-page HTML application. `index.html` owns semantic content, `assets/styles.css` owns visual design and responsive layout, `assets/main.js` owns small interactions, and `assets/images/` stores public display images.

**Tech Stack:** HTML, CSS, vanilla JavaScript, Git, GitHub Pages project site.

---

## File Structure

- Create `index.html`: full page content and section structure.
- Create `assets/styles.css`: visual system, responsive layout, cards, hero, timeline, gallery placeholders.
- Create `assets/main.js`: smooth scrolling, copy Douyin ID, small reveal-on-scroll interaction.
- Create `assets/images/luxuran-photo.jpg`: copied from `D:\我的文档\简历\卢叙燃照片.jpg`.
- Keep `docs/superpowers/specs/2026-07-06-personal-showcase-design.md` as the design basis.

## Task 1: Assets And Base Files

**Files:**
- Create: `assets/images/luxuran-photo.jpg`
- Create: `index.html`
- Create: `assets/styles.css`
- Create: `assets/main.js`

- [ ] **Step 1: Copy the profile photo**

Run:

```powershell
New-Item -ItemType Directory -Force -Path 'assets\images' | Out-Null
Copy-Item -Path 'D:\我的文档\简历\卢叙燃照片.jpg' -Destination 'assets\images\luxuran-photo.jpg' -Force
```

Expected: `assets/images/luxuran-photo.jpg` exists.

- [ ] **Step 2: Create empty base files**

Run:

```powershell
New-Item -ItemType File -Force -Path 'index.html','assets\styles.css','assets\main.js' | Out-Null
```

Expected: the three files exist and are ready to edit.

## Task 2: Page Content

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Write semantic HTML**

Create a full static page with:

- hero title "这一路，我在认真生活";
- Douyin ID `98120706666`;
- navigation links to story, highlights, honors, life;
- about section;
- values section;
- selected highlights;
- honors;
- life-record placeholders;
- closing sentence "我还在路上，但我一直认真向前。";
- no CET score details;
- no volunteer-hour details;
- no scraped Douyin media.

- [ ] **Step 2: Verify content markers**

Run:

```powershell
[Console]::OutputEncoding=[System.Text.Encoding]::UTF8
Select-String -Path 'index.html' -Pattern '这一路，我在认真生活|98120706666|Unitree B2|AMP|MPC-SECBF|我还在路上'
Select-String -Path 'index.html' -Pattern 'CET-4：|CET-6：|243.40|深圳市志愿者服务记录'
```

Expected: the first command finds content markers; the second command returns no matches.

## Task 3: Visual Design

**Files:**
- Modify: `assets/styles.css`

- [ ] **Step 1: Write the CSS**

Create a polished, responsive style with:

- warm white page background;
- deep ink text;
- blue-green accents;
- soft amber highlights;
- strong hero layout with real portrait image;
- card layouts for values, highlights, honors, and future media placeholders;
- responsive behavior for mobile and desktop;
- no purple-heavy gradients;
- no decorative orb/blob backgrounds.

- [ ] **Step 2: Verify CSS markers**

Run:

```powershell
Select-String -Path 'assets\styles.css' -Pattern 'hero|portrait|highlight-card|media-placeholder|@media'
```

Expected: all major style markers appear.

## Task 4: Interactions

**Files:**
- Modify: `assets/main.js`

- [ ] **Step 1: Write JavaScript**

Add:

- smooth anchor scrolling;
- copy-to-clipboard for Douyin ID;
- reveal-on-scroll class toggling with `IntersectionObserver`;
- fallback when clipboard API is unavailable.

- [ ] **Step 2: Verify JS markers**

Run:

```powershell
Select-String -Path 'assets\main.js' -Pattern 'IntersectionObserver|clipboard|douyin|scrollIntoView'
```

Expected: all interaction markers appear.

## Task 5: Preview And Commit

**Files:**
- Inspect: `index.html`
- Inspect: `assets/styles.css`
- Inspect: `assets/main.js`

- [ ] **Step 1: Open local page**

Open `index.html` directly or through a local static server.

Expected: page loads without a build step.

- [ ] **Step 2: Browser inspect**

Use browser preview to check:

- first screen has a strong portrait-led visual hierarchy;
- text is readable;
- future media placeholders do not pretend to be real content;
- Douyin ID appears;
- page feels bright, sincere, and upward-looking.

- [ ] **Step 3: Commit**

Run:

```powershell
git add index.html assets docs
git commit -m "Build personal showcase static site"
```

Expected: commit succeeds.

## Task 6: Remote Setup

**Files:**
- Git remote configuration.

- [ ] **Step 1: Add GitHub remote**

Run:

```powershell
git remote add origin https://github.com/Rechardluxry/personal-showcase.git
```

If `origin` already exists, run:

```powershell
git remote set-url origin https://github.com/Rechardluxry/personal-showcase.git
```

- [ ] **Step 2: Push when GitHub network is reachable**

Run:

```powershell
git push -u origin main
```

Expected: branch `main` is pushed to `Rechardluxry/personal-showcase`.
