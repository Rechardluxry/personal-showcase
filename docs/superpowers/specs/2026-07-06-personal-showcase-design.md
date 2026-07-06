# Personal Showcase Website Design

Date: 2026-07-06
Project: `D:\我的文档\简历\个人风采展示网站`

## Goal

Build a local static personal showcase website that feels sincere, bright, upward-looking, and visually memorable. The site should help others see Lu Xuran as a person with technical ability, self-discipline, curiosity, warmth, and an active life attitude.

The first version is local-first. Deployment can happen through the GitHub project repository `https://github.com/Rechardluxry/personal-showcase`, published by GitHub Pages at `https://rechardluxry.github.io/personal-showcase/`.

## Audience

- Friends, classmates, collaborators, and people who want a more vivid impression than a resume can provide.
- A personally important viewer who should see both excellence and a grounded, positive life attitude.
- Future visitors who may discover the site through a GitHub Pages project link.

## Tone

The tone should be confident but not boastful, warm but not sentimental, and visually polished without becoming a flashy confession page. It should avoid exaggerated romantic language, artificial marketing copy, or pressure-heavy wording.

Core feeling:

- sincere;
- energetic;
- reliable;
- growing;
- warm;
- technically capable.

## Content Sources

- Existing professional homepage: `D:\我的文档\简历\个人网站`
- Personal profile photo: `D:\我的文档\简历\卢叙燃照片.jpg`
- Douyin ID: `98120706666`

The first version will not scrape, download, or embed Douyin videos. It will show the Douyin ID as a life-record entrance and reserve areas for future real photos, GIFs, or video screenshots supplied by the user.

## Structure

### 1. Hero

Main message: "这一路，我在认真生活"

The first screen should include:

- a strong personal photo;
- concise introduction;
- Douyin ID `98120706666`;
- buttons for "看看我的故事" and "科研主页";
- a line that communicates steady growth and positive life energy.

### 2. About

Introduce the person beyond labels:

- Shenzhen University control science and engineering master's student;
- robotics navigation, legged robotics, embodied intelligence;
- a person who keeps learning, building, documenting, and becoming more reliable.

### 3. Values

Show four traits as short cards:

- 自律：把长期目标拆成每天能做的事;
- 好奇：愿意理解系统背后的原理;
- 热爱：把学习、运动、记录和生活都认真对待;
- 可靠：关键任务中愿意承担、调试、复盘和交付。

### 4. Highlights

Show professional highlights borrowed from the existing personal homepage:

- `Unitree B2` navigation and `OpenClaw` embodied control integration;
- small Pi biped robot `AMP` and `Sim2Sim` work;
- `MPC-SECBF` semantic dynamic obstacle avoidance research;
- ROS logistics car and unmanned vehicle projects.

Each highlight should explain what the project shows about the person: system integration, persistence in debugging, research curiosity, and hands-on robotics ability.

### 5. Growth And Honors

Include selected honors without overloading the page:

- Shenzhen University 2025 master's academic scholarship special award;
- DeepBlue Academy legged robot motion control outstanding student;
- Blue Bridge Cup Guangdong division award;
- Intelligent vehicle competition award;
- mathematical modeling award;
- NVIDIA deep learning certificate;
- Datawhale AI summer camp outstanding learner.

Avoid exposing CET score details or volunteer-hour details.

### 6. Life Record

Present Douyin ID `98120706666` as a life-record entrance. Include empty but polished placeholders for future real media:

- life snapshots;
- robot project moments;
- training or daily life;
- travel, campus, or memorable frames.

The placeholders must clearly invite future replacement and must not pretend to be real content.

### 7. Closing

End with a restrained sentence:

"我还在路上，但我一直认真向前。"

## Visual Direction

Use a bright, modern static page with:

- warm white background;
- deep ink text;
- blue-green technical accents;
- soft amber highlights;
- large but restrained hero area;
- photo-led visual hierarchy;
- smooth section rhythm;
- no purple-heavy gradient theme;
- no decorative orb/blob backgrounds;
- no fake media thumbnails.

## Technical Scope

Create a local static site:

- `index.html`;
- `assets/styles.css`;
- `assets/main.js`;
- `assets/images/`.

The page should work by opening `index.html` directly in a browser. A local dev server may be used only for preview convenience.

## Privacy And Safety

- Only use assets available locally and appropriate for public display.
- Do not log in to Douyin.
- Do not scrape Douyin.
- Do not download or embed private social-media content.
- Future GitHub deployment should include only media the user explicitly wants public.

## Deployment Target

- Repository: `https://github.com/Rechardluxry/personal-showcase`
- Expected GitHub Pages URL: `https://rechardluxry.github.io/personal-showcase/`
- Recommended Pages source after push: `Deploy from a branch`, branch `main`, folder `/root`.

## Verification

- Open the local page in a browser and inspect the first screen and full-page layout.
- Check desktop and mobile-ish widths where practical.
- Confirm the Douyin ID is present.
- Confirm no CET score details or volunteer-hour details appear.
- Confirm local files are committed and ready for a future GitHub remote.
