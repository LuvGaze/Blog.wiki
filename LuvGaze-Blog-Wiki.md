<div align="center">

<!-- ===== 顶部渐变波浪头图（capsule-render）===== -->
![header](https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=230&section=header&text=LuvGaze%20Blog&fontSize=54&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Wiki%20%C2%B7%20%E9%A1%B9%E7%9B%AE%E6%96%87%E6%A1%A3&descAlignY=56&descSize=18)

<!-- ===== 打字机动画标语 ===== -->
[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3200&pause=900&color=B39DDB&center=true&vCenter=true&width=800&height=56&lines=%E4%B8%80%E5%8F%AA%E5%96%B5%E2%81%B9;Astro%207%20%2B%20Svelte%205%20%2B%20TypeScript;Markdown%20Driven%20Blog%20Engine;Wiki%20%7C%20Docs%20%7C%20Guide)](https://git.io/typing-svg)

<!-- ===== 仓库状态徽章墙 ===== -->
[![Stars](https://img.shields.io/github/stars/LuvGaze/Blog?style=flat-square&logo=github&label=Stars&color=B39DDB)](https://github.com/LuvGaze/Blog/stargazers)
[![Forks](https://img.shields.io/github/forks/LuvGaze/Blog?style=flat-square&logo=github&label=Forks&color=78AB9C)](https://github.com/LuvGaze/Blog/network/members)
[![Issues](https://img.shields.io/github/issues/LuvGaze/Blog?style=flat-square&logo=github&label=Issues&color=9C7BD9)](https://github.com/LuvGaze/Blog/issues)
[![Last Commit](https://img.shields.io/github/last-commit/LuvGaze/Blog?style=flat-square&logo=github&label=Last%20Commit&color=B39DDB)](https://github.com/LuvGaze/Blog/commits)
[![Visitors](https://komarev.com/ghpvc/?username=LuvGaze&label=Visitors&color=B39DDB&style=flat-square)](https://github.com/LuvGaze/Blog)

<!-- ===== 技术栈徽章 ===== -->
![Astro 7](https://img.shields.io/badge/Astro-7-FF5D01?style=flat-square&logo=astro&logoColor=white)
![Svelte 5](https://img.shields.io/badge/Svelte-5-FF3E00?style=flat-square&logo=svelte&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-38BDF8?style=flat-square&logo=tailwindcss&logoColor=white)
![Node](https://img.shields.io/badge/Node-%E2%89%A5%2020-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-9-F69220?style=flat-square&logo=pnpm&logoColor=white)

**🌐 <a href="https://LuvGaze.com">在线预览</a> · 🖥️ <a href="https://github.com/LuvGaze/Blog">主仓库</a> · 🔥 <a href="https://github.com/CuteLeaf/Firefly">上游主题 Firefly</a>**

</div>

> [!NOTE]
> 本页是 **LuvGaze Blog** 的项目 Wiki 首页。内容与仓库 [`README.md`](https://github.com/LuvGaze/Blog/blob/master/README.md) 互为补充：
> README 适合快速了解与技术选型，本 Wiki 更偏向 **安装、配置、内容维护与部署** 的操作手册。
> 将本文件内容粘贴到 GitHub Wiki 的 **Home** 页面即可使用（Wiki 支持 Mermaid、Alerts、折叠块与徽章）。

---

## 目录

| 章节 | 说明 |
| --- | --- |
| [1. 项目简介](#1-项目简介) | 这是什么、能做什么 |
| [2. 架构总览](#2-架构总览) | 三层架构与数据流 |
| [3. 快速开始](#3-快速开始) | 环境、安装、启动 |
| [4. 构建流水线](#4-构建流水线) | `pnpm build` 做了什么 |
| [5. 内容模块](#5-内容模块) | 15 个 Markdown 内容集合 |
| [6. 配置系统](#6-配置系统) | `src/config/` 模块化配置 |
| [7. 主题与壁纸](#7-主题与壁纸) | 单主色 + 形态/磨砂双层壁纸 |
| [8. 侧边栏与组件](#8-侧边栏与组件) | 左右栏组件与小组件 |
| [9. 管理后台](#9-管理后台) | Express + TS 可视化后台 |
| [10. 环境变量](#10-环境变量) | 高德 Key 与访问口令 |
| [11. 部署](#11-部署) | GitHub Actions 原子发布 |
| [12. 常见问题](#12-常见问题) | FAQ |
| [13. 项目结构](#13-项目结构) | 目录树 |
| [14. 技术栈](#14-技术栈) | 依赖与工具链 |
| [15. 贡献与许可](#15-贡献与许可) | 参与方式与版权 |

---

## 1. 项目简介

> [!IMPORTANT]
> **LuvGaze Blog** 是一个基于 [Firefly](https://github.com/CuteLeaf/Firefly) 深度二次开发的现代化个人博客。
> 文章、书架、影视、番组、游戏、音乐、相册、足迹、账单、更新日志、笔记本……**全部内容用 Markdown / YAML 托管**，
> 配备 **Express + TypeScript 可视化后台** 与 **脚本化构建流水线** —— 改内容不用碰一行代码。

<div align="center">

| 关键词 | 一句话描述 |
| :---: | --- |
| 🧱 **内容驱动** | 15 个内容集合，全部 Markdown / YAML |
| 🎨 **单主色主题** | 一个 16 进制主色推导整套色族（OKLCH） |
| 🖼️ **双层壁纸** | 形态层（banner / fullscreen）+ 磨砂叠加层可同时存在 |
| 🖥️ **可视化后台** | 表单化编辑 14 个模块，保留 YAML 引号与配置注释 |
| 🚀 **零停机部署** | GitHub Actions → rsync → 原子替换线上目录 |
| 🔍 **构建期优化** | 图标按需内联、LQIP 占位、字体子集化、Pagefind 全文搜索 |

</div>

### 亮点速览

- **视觉与交互** —— 毛玻璃悬浮胶囊导航、滚动收缩、滑动高亮；樱花飘落 🌸、打字机文本 ⌨️、图片像素揭示、Fancybox 灯箱、Live2D / Spine 看板娘。
- **页面模块** —— 首页横幅与「最近更新」聚合、文章置顶轮播 + 网格/列表切换、文章详情 AI 摘要卡、**3D 书架**、相册瀑布流、高德足迹地图、账单统计仪表盘。
- **工程化** —— 双层响应式侧边栏、内容 schema 校验、全站访问口令、构建期自动化。

---

## 2. 架构总览

项目整体是 **内容层 → 渲染层 → 交付层** 的三层结构，后台作为旁路可写回内容层。

```mermaid
flowchart LR
    subgraph L1["📄 内容层 · Markdown / YAML"]
        direction TB
        posts["📝 文章"] --- books["📚 书架"] --- movies["🎬 影视 / 番组 / 音乐"]
        games["🎮 游戏"] --- gallery["🖼️ 相册"] --- travel["🧭 足迹"]
        bills["💰 账单"] --- notebooks["📓 笔记本"] --- friends["🤝 友链 / 朋友圈"]
    end

    subgraph L2["⚙️ 渲染层 · Astro 7 + Svelte 5"]
        direction TB
        config["src/config 站点配置"] --> pages["页面路由 + 组件"]
        md["remark / rehype 插件"] --> pages
    end

    subgraph L3["🚀 交付层"]
        dist["dist/ 静态站点"] --> server["Nginx 服务器"]
    end

    L1 --> L2 --> L3
    admin["🖥️ admin 后台 · Express"] -. "可视化读写" .-> L1

    style L1 fill:#f5f0ff,stroke:#9C7BD9,color:#333
    style L2 fill:#eef7f3,stroke:#78AB9C,color:#333
    style L3 fill:#fdf3e5,stroke:#F7C263,color:#333
```

> [!TIP]
> **一句话理解**：内容层是「数据」，渲染层是「模板」，交付层是「成品」。
> 你日常只需要动内容层（写 Markdown）和配置层（改 `src/config/`），渲染与交付都是自动的。

---

## 3. 快速开始

### 环境要求

```text
Node.js  ≥ 20   （CI 使用 22）
pnpm     ≥ 9    （项目通过 only-allow 强制使用 pnpm）
```

> [!WARNING]
> 项目在 `preinstall` 阶段执行 `npx only-allow pnpm`。使用 `npm` / `yarn` 安装会直接失败，请务必使用 **pnpm**。

### 前端博客

```bash
# 1. 克隆
git clone https://github.com/LuvGaze/Blog.git
cd Blog

# 2. 安装依赖
pnpm install

# 3. 启动开发服务器 → http://localhost:4321
pnpm dev

# 4. 生产构建 → dist/
pnpm build

# 5. 本地预览构建产物
pnpm preview
```

### 可视化后台（可选）

```bash
cd admin
pnpm install
cp .env.example .env     # Windows: copy .env.example .env
pnpm dev                 # 后台 → http://localhost:8899/admin
```

### 常用脚本

| 命令 | 说明 |
| --- | --- |
| `pnpm dev` / `pnpm start` | 启动开发服务器 |
| `pnpm build` | 生产构建（图标 + LQIP + Astro + 字体子集 + 搜索索引） |
| `pnpm preview` | 预览构建产物 |
| `pnpm check` | Astro 类型与诊断检查 |
| `pnpm type-check` | 仅 TypeScript 检查 |
| `pnpm new-post "标题"` | 极速新建文章 |
| `pnpm lint` / `pnpm format` | Biome 检查 / 格式化 |
| `pnpm icons` / `pnpm lqips` | 单独生成图标 / LQIP |

<details>
<summary><b>📄 新建一篇文章的最小流程</b></summary>

<br/>

1. 运行 `pnpm new-post "我的标题"`，脚本会在 `src/content/posts/` 生成带 frontmatter 的 Markdown 文件；
2. 编辑正文（支持代码高亮、数学公式、Mermaid、PlantUML 等）；
3. 需要私密文章时，在 frontmatter 写入 `password: "你的口令"`（**必须用双引号包裹**）；
4. `pnpm dev` 或 `pnpm build` 即可看到效果。

</details>

---

## 4. 构建流水线

`pnpm build` 并不是单纯地跑 `astro build`，而是一条包含 5 个阶段的流水线：

```mermaid
flowchart TD
    A["pnpm build"] --> B["1 · generate-icons.js<br/>扫描图标 → icons.ts"]
    B --> C["2 · generate-lqips.ts<br/>生成 LQIP 占位图"]
    C --> D["3 · astro build<br/>输出 dist/"]
    D --> E["4 · subset-fonts.ts<br/>字体子集化 woff2"]
    E --> F["5 · pagefind --site dist<br/>生成全文搜索索引"]

    style A fill:#f5f0ff,stroke:#9C7BD9,color:#333
    style F fill:#eef7f3,stroke:#78AB9C,color:#333
```

> [!IMPORTANT]
> `src/constants/icons.ts`、`src/constants/lqips.json` 等 **是构建产物**，已加入 `.gitignore`，无需（也不应）提交到仓库。
> 若构建报错找不到它们，执行 `pnpm icons` 与 `pnpm lqips`，或直接跑完整的 `pnpm build`。

<details>
<summary><b>⚡ 各阶段做了什么</b></summary>

<br/>

| 阶段 | 脚本 | 产出 |
| :---: | --- | --- |
| 1 | `scripts/generate-icons.js` | 扫描源码中引用的图标名，按需内联为 `icons.ts` |
| 2 | `scripts/generate-lqips.ts` | 为封面图生成低质量占位图（LQIP），首屏不再白闪 |
| 3 | `astro build` | 渲染全部页面到 `dist/` |
| 4 | `scripts/subset-fonts.ts` | 按实际用字裁剪字体，输出 `woff2` 子集 |
| 5 | `pagefind` | 为 `dist/` 生成静态全文搜索索引 |

</details>

---

## 5. 内容模块

所有内容以 **Markdown / YAML** 存放于 `src/content/`，新增内容 **无需编写代码**。
字段约束统一由 [`src/content.config.ts`](https://github.com/LuvGaze/Blog/blob/master/src/content.config.ts) 定义。

| 模块 | 目录 | 说明 |
| --- | --- | --- |
| 📝 文章 | `src/content/posts/` | 代码高亮、数学公式、Mermaid、文章加密（AES-256） |
| 📚 书架 | `src/content/books/` | 封面、评分、阅读状态，3D 卡片悬浮翻转 |
| 🎬 影视 | `src/content/movies/` | 电影 / 剧集 / 动漫 / 纪录片，分类与评分 |
| 🔖 番组 | `src/content/movies/` | `category: real` + `subcategory: anime` |
| 🎵 音乐 | `src/content/movies/` | Meting 接入音频、封面与自动歌词 |
| 🎮 游戏 | `src/content/games/` | 游戏管理与评分 |
| 🖼️ 相册 | `src/content/gallery/` | `images` 数组或扫描本地目录 |
| 🧭 足迹 | `src/content/travel/` | 高德足迹地图，`province` / `city` / `visitCount` |
| 📋 规划 | `src/content/plans/` | 待办规划，`updated` 记录修改时间 |
| 💰 账单 | `src/content/bills/` | 收支流水，受全站口令保护 |
| 🕘 更新日志 | `src/content/changelog/` | 版本记录，同日按版本号排序 |
| 📓 笔记本 | `src/content/notebooks/` | 多级目录 + 单篇笔记，`title` + `order` |
| 🤝 友链 | `src/content/friends/` + `friend-groups/` | 截图卡片（7:5），支持自定义分组 |
| 💬 朋友圈 | `src/content/moments/` | 短动态 |
| 🌐 导航 | `src/content/website/` | 文件夹式分类，`_index.json` 管顺序与图标 |
| 📄 关于我 | `src/content/spec/` | `.mdx` 组件化内容 |

### 内容如何变成页面

```mermaid
flowchart LR
    subgraph S["src/content/"]
        c1["posts/*.md"]
        c2["books/*.md"]
        c3["travel/*.md"]
    end
    schema["content.config.ts<br/>字段校验"] --> build["Astro 渲染"]
    S --> schema --> build
    build --> out["/posts/ · /books/ · /travel/ 页面"]

    style schema fill:#f5f0ff,stroke:#9C7BD9,color:#333
    style out fill:#eef7f3,stroke:#78AB9C,color:#333
```

> [!TIP]
> 各内容类型的 **字段写法与示例**，可直接参考站内教程《博客功能使用教程》，
> 或使用可视化后台 [`admin/`](https://github.com/LuvGaze/Blog/tree/master/admin) 编辑。

<details>
<summary><b>📓 笔记本排序规则</b></summary>

<br/>

在 `_index.json`（目录级）或单篇笔记的 `.md` frontmatter 中写入 `order`，
**数字越大越靠前**。目录顺序由所在目录的 `_index.json` 决定。

</details>

<details>
<summary><b>🌐 网站导航排序规则（文件夹即分类）</b></summary>

<br/>

- 每个分类是 `src/content/website/` 下的一个**文件夹**；
- 分类顺序 / 图标 / 显示名由文件夹内的 `_index.json` 控制：

```json
{
  "name": "学习网站",
  "icon": "mdi:school",
  "order": 10
}
```

- `order` **数字越大分类越靠前**（与笔记本一致）；分类内网站按网站文件的 `order` **越小越靠前**；
- 分类由文件夹决定，网站文件里 **不用再写 `category`**。

> [!NOTE]
> 新增一个分类 = 新建一个文件夹 + 放一个 `_index.json`。无需改动任何页面代码。

</details>

<details>
<summary><b>🧭 足迹数据字段</b></summary>

<br/>

`src/content/travel/` 下每个 `.md` 至少包含：

```yaml
---
province: 广东省
city: 深圳市
visitCount: 3
---
```

只有「省市」时，可由高德 Web 服务 Key 自动补全经纬度，也可在后台手动填写 `lat` / `lng`。

</details>

---

## 6. 配置系统

绝大多数功能 **无需改动组件逻辑**，只需调整 `src/config/` 下的模块化配置。

```mermaid
flowchart LR
    cfg["src/config/*.ts"] --> pages["页面 / 组件"]
    cfg --> theme["主题色 · 导航 · 页脚"]
    cfg --> widgets["侧边栏 · 小组件"]
    cfg --> services["评论 · 音乐 · 统计"]
    cfg --> effects["特效 · 字体 · 看板娘"]

    style cfg fill:#f5f0ff,stroke:#9C7BD9,color:#333
```

<details>
<summary><b>⚙️ 核心配置文件一览（点击展开）</b></summary>

<br/>

| 文件 | 作用 |
| --- | --- |
| `siteConfig.ts` | 站点信息、主色、页面宽度、卡片样式、分类栏开关 |
| `navBarConfig.ts` | 导航栏菜单结构与 `LinkPresets` |
| `navMenuConfig.ts` | 顶部菜单节点（含朋友圈入口开关） |
| `sidebarConfig.ts` | 左右侧边栏组件、排序、粘性与文章页显隐 |
| `backgroundWallpaper.ts` | 壁纸形态、磨砂叠加层与参数 |
| `commentConfig.ts` | 评论系统（Twikoo / Waline / Artalk / Giscus / Disqus） |
| `musicConfig.ts` | 音乐播放器、歌单、Meting API |
| `footerConfig.ts` + `FooterConfig.html` | 页脚内容与版权开关 |
| `weatherConfig.ts` | 天气组件（城市、显示项） |
| `relationshipConfig.ts` | 恋爱计时器（纪念日） |
| `accessConfig.ts` | 全站访问口令与受保护路由 |
| `analyticsConfig.ts` | 统计服务（Google Analytics / Clarity / Umami / 51la） |
| `coverImageConfig.ts` | 封面图与随机封面 API |
| `effectsConfig.ts` | 动画特效（樱花等） |
| `fontConfig.ts` | 字体与子集化配置 |
| `pioConfig.ts` | 看板娘（Spine / Live2D） |

</details>

> [!CAUTION]
> 修改配置后请执行 `pnpm build` 确认无报错；涉及环境变量的配置（见 [第 10 节](#10-环境变量)）在本地需写入 `.env`。

---

## 7. 主题与壁纸

这一部分是本项目相对上游 **改动最大的个性化能力**，也是配置时最容易踩坑的地方。

### 7.1 单主色主题

只需在 `siteConfig.themeColor.color` 填写 **一个 16 进制主色**，全套色族（浅色 / 深色 / 悬停 / 边框）由 **色相（hue）自动推导**：

```ts
// src/config/siteConfig.ts
themeColor: {
    color: "#B39DDB",   // 只填这一个颜色
    fixed: false,       // 是否禁止用户改主题色
}
```

> [!WARNING]
> `#000000` 这类 **没有色相 / 彩度** 的颜色会退回默认色相族。
> 想获得完整的色族推导效果，请填写 **真实的有彩色**（如 `#B39DDB`）。
> 全站所有原先使用「色相 0–360」的地方，现均已改为由 `--primary-hue` 推导的当前色。

### 7.2 双层壁纸系统（形态层 + 磨砂叠加层）

壁纸被拆成 **两层**，可自由组合：

| 层 | 元素 | 作用 |
| :---: | --- | --- |
| 🖼️ **形态层** | `#wallpaper-wrapper` | 决定图片怎么摆：`banner` 横幅 / `fullscreen` 全屏 / `none` 无 |
| 🌫️ **磨砂叠加层** | `#wallpaper-frost` | 独立的固定层，`position:fixed` + 半透明 + 模糊，垫在内容之下 |

> [!TIP]
> **两层可以同时存在**：上层是清晰、不透明的封面大图（形态层），下层是同一张图的半透明磨砂背景（磨砂层），
> 从而在保留「清晰封面」的同时获得「磨砂背景」的观感。

**配置示例**（[`src/config/backgroundWallpaper.ts`](https://github.com/LuvGaze/Blog/blob/master/src/config/backgroundWallpaper.ts)）：

```ts
export const backgroundWallpaper: BackgroundWallpaperConfig = {
    mode: "fullscreen",        // 首页：全屏壁纸
    subpageMode: "banner",     // 非首页：横幅壁纸
    switchable: false,         // 关闭手动切换，避免过渡抖动
    overlay: {
        pages: "all",          // 磨砂效果生效范围：all | home | subpage | none
        zIndex: -1,
        opacity: 0.8,          // 磨砂层不透明度
        blur: 10,              // 磨砂层模糊度（px）
        cardOpacity: 0.5,      // 卡片透明模式下的卡片不透明度
    },
};
```

**组合效果对照表**

| `mode` / `subpageMode` | `overlay.pages` | 首页效果 | 非首页效果 |
| :---: | :---: | --- | --- |
| `fullscreen` / `banner` | `all` | 清晰全屏图 + 磨砂背景 | 清晰横幅 + 磨砂背景 |
| `fullscreen` / `banner` | `home` | 清晰全屏图 + 磨砂背景 | 清晰横幅（无磨砂） |
| `fullscreen` / `banner` | `none` | 清晰全屏图 | 清晰横幅 |
| `overlay` | — | 全屏磨砂（形态层自身即磨砂） | 同左 |

```mermaid
flowchart TD
    P["页面路径 pathname"] --> H{"是首页?"}
    H -- 是 --> M["mode"]
    H -- 否 --> SM["subpageMode"]
    M --> FORM["形态层 #wallpaper-wrapper<br/>banner / fullscreen / overlay / none"]
    SM --> FORM
    P --> OE{"overlay.pages 命中本页?"}
    OE -- 是 --> FROST["磨砂层 #wallpaper-frost<br/>fixed · 半透明 · 模糊"]
    OE -- 否 --> NOFROST["不渲染磨砂层"]
    FORM --> VIEW["最终画面：清晰封面 + 磨砂背景"]

    style FORM fill:#fdf3e5,stroke:#F7C263,color:#333
    style FROST fill:#f5f0ff,stroke:#9C7BD9,color:#333
```

> [!IMPORTANT]
> **图片一致性**：磨砂层与封面层 **始终使用同一张图**。轮播时，封面随机首图或切换后，
> 磨砂层会实时同步为封面当前那张图，无需额外配置。

<details>
<summary><b>🌫️ 磨砂参数微调（opacity / blur / cardOpacity）</b></summary>

<br/>

- `overlay.opacity`：磨砂层不透明度，`0–1`，越大背景越实、越不磨砂；
- `overlay.blur`：磨砂层模糊度，单位 `px`，越大越糊；
- `overlay.cardOpacity`：开启卡片透明时，内容卡片的不透明度；
- `overlay.switchable`：是否允许访客在控制面板实时调整上述参数（支持统一开关或分项开关）。

> 控制面板中的「透明度 / 模糊度」滑块仅在相关模式下显示。

</details>

### 7.3 其他视觉特性

- 毛玻璃 **悬浮胶囊导航**：三段式椭圆、滚动收缩、滑动高亮、明暗自适应；
- **深色 / 浅色**主题一键切换并跟随系统；
- 趣味特效：樱花 🌸、打字机 ⌨️、图片像素揭示、Fancybox 灯箱、Spine / Live2D 看板娘。

---

## 8. 侧边栏与组件

侧边栏为 **左右双栏、组件化**，每个组件的归属、排序、粘性定位与文章页显隐都可在 `sidebarConfig.ts` 中配置。

```mermaid
flowchart LR
    SC["sidebarConfig.ts"] --> L["左侧栏 left"]
    SC --> R["右侧栏 right"]
    L --> LW["Profile · Weather · Music<br/>Calendar · Announcement"]
    R --> RW["Categories · Tags · SiteStats<br/>RecentUpdates · TOC"]

    style SC fill:#f5f0ff,stroke:#9C7BD9,color:#333
```

<details>
<summary><b>🧩 可用侧栏小组件</b></summary>

<br/>

| 组件 | 说明 |
| --- | --- |
| 👤 Profile | 头像、昵称、签名、社交图标 |
| 🌤️ 天气 | 三列整组轮换 · AQI + 高低温 · 湿度 / 风力 / 空气质量 |
| 💞 恋爱计时器 | 纪念日起算，仅显示总天数 |
| 🎵 音乐 | 播放器、歌单与歌词 |
| 📅 日历 | 月历 + 年度热力图 |
| 🕘 最近更新 | 多源内容聚合 |
| 🏷️ 分类 / 标签 | 站点分类与标签导航 |
| 📈 站点统计 | 访问统计 |
| 📖 目录 | 文章详情页目录 |

</details>

> [!NOTE]
> 侧栏所有卡片组件统一使用 `WidgetLayout` 提供的外壳与标题样式（圆角、边框、阴影、主题色标题竖条），
> 因此视觉风格保持一致；主题色标题竖条会自动跟随你的 `themeColor.color`。

---

## 9. 管理后台

<div align="center">

<img src="https://skillicons.dev/icons?i=nodejs,typescript,express,tsx&theme=dark" alt="admin stack" />

</div>

`admin/` 目录内置一套 **独立运行的可视化后台**，直接读写博客的 `src/content/` 与 `src/config/`：

- **14 个内容模块**：文章 / 相册 / 笔记 / 书架 / 游戏 / 影视 / 友链 / 朋友圈 / 规划 / 旅行 / 账单 / 网站导航 / 更新日志 / 关于我。
- **表单化编辑**：按字段定义自动渲染控件，**YAML 引号与换行风格原样保留**写回。
- **配置在线编辑**：站点、侧边栏、评论、音乐、页脚等 TS 配置结构化改写，保留注释与格式。
- **备份与恢复**：更新 / 删除自动备份，支持整模块快照与单条恢复。

```mermaid
flowchart LR
    U["👤 管理员"] --> AD["admin/ · Express + TS<br/>:8899"]
    AD -->|"读写"| C["src/content/ 内容"]
    AD -->|"结构化改写"| CFG["src/config/ 配置"]
    AD -->|"备份"| BK["admin/backup/ 快照"]

    style AD fill:#f5f0ff,stroke:#9C7BD9,color:#333
```

> [!WARNING]
> 后台首次登录后请 **立即修改管理员密码**；`.env` 中的密钥切勿提交到仓库。

---

## 10. 环境变量

足迹地图依赖高德（AMap）JS API，构建期需注入以下变量（本地写入 `.env`，CI 通过仓库 Secrets 注入）：

```dotenv
# 足迹地图底图渲染（Web 端 JS API）
PUBLIC_AMAP_KEY_PLACES=你的高德 Web 端 Key
PUBLIC_AMAP_SECURITY_JS_CODE=对应的安全密钥

# 自动地理编码（Web 服务，可选）
PUBLIC_AMAP_GEO_KEY=你的高德 Web 服务 Key
PUBLIC_AMAP_GEO_SECRET=对应的安全密钥

# 全站访问口令（保护账单等受限页面）
GATE_PASSWORD=全站访问口令
```

> [!WARNING]
> - 缺少 `PUBLIC_AMAP_SECURITY_JS_CODE` 会导致 **地图底图白屏**（JS API 2.0 多数需要安全密钥）；
> - `GATE_PASSWORD` 保护账单等受限页面，请使用 **足够复杂** 的口令。

---

## 11. 部署

推送 `master` 分支即触发 [`.github/workflows/deploy.yml`](https://github.com/LuvGaze/Blog/blob/master/.github/workflows/deploy.yml)：
构建 → rsync 增量同步到服务器临时目录 → 校验非空 → **原子替换** 线上目录，实现零停机发布。

```mermaid
sequenceDiagram
    autonumber
    participant Dev as 开发者
    participant GA as GitHub Actions
    participant SRV as 服务器
    Dev->>GA: git push（master）
    GA->>GA: pnpm install && pnpm build
    GA->>SRV: rsync dist/ → Blog_Tmp
    SRV->>SRV: 校验 Blog_Tmp 非空
    SRV->>SRV: 原子替换 Blog/ 目录
    SRV-->>Dev: ✅ 新版上线
```

在 **Settings → Secrets and variables → Actions** 中配置以下 Secrets：

| Secret | 用途 |
| --- | --- |
| `PUBLIC_AMAP_KEY_PLACES` / `PUBLIC_AMAP_SECURITY_JS_CODE` | 足迹地图 Web 端 Key 与安全码 |
| `PUBLIC_AMAP_GEO_KEY` / `PUBLIC_AMAP_GEO_SECRET` | 地理编码 Web 服务 Key 与密钥 |
| `GATE_PASSWORD` | 全站访问口令 |
| `SSH_PRIVATE_KEY` / `SERVER_HOST` / `SERVER_PORT` | 服务器部署凭据 |

> [!NOTE]
> 也可 `pnpm build` 后手动将 `dist/` 部署到任意静态托管或对象存储（Cloudflare Pages / Vercel / Netlify 等）。

<details>
<summary><b>🔁 部署时序（横向版）</b></summary>

<br/>

```mermaid
flowchart LR
    A["git push master"] --> B["GitHub Actions<br/>build"]
    B --> C["rsync → Blog_Tmp"]
    C --> D{"Blog_Tmp 非空?"}
    D -- 是 --> E["原子替换 Blog/"]
    D -- 否 --> F["❌ 中止，保留旧版"]
    E --> G["✅ 零停机上线"]

    style G fill:#eef7f3,stroke:#78AB9C,color:#333
    style F fill:#fdecec,stroke:#e57373,color:#333
```

</details>

---

## 12. 常见问题

<details>
<summary><b>构建报错找不到 <code>icons.ts</code> / <code>lqips.json</code>？</b></summary>

<br/>

这两个文件是构建产物。执行 `pnpm icons` 与 `pnpm lqips` 生成，或直接跑完整的 `pnpm build`。

</details>

<details>
<summary><b>足迹地图 / 账单页白屏或无法访问？</b></summary>

<br/>

检查 `.env` 中的高德 Key、安全码是否完整，以及 `GATE_PASSWORD` 是否正确注入。

</details>

<details>
<summary><b>壁纸磨砂效果没生效 / 封面和背景图不一样？</b></summary>

<br/>

- 确认 `overlay.pages` 覆盖了当前页面（`all` / `home` / `subpage`）；
- 确认没有与形态层的 `filter` 规则冲突（本项目已修复：磨砂层是独立图层，不会再被形态层的 `filter:none` 覆盖）；
- 图片不一致：磨砂层会跟随封面当前图同步；若仍异常，请清理浏览器缓存后重试。

</details>

<details>
<summary><b>侧栏某个组件样式和其他不一样？</b></summary>

<br/>

所有侧栏组件应统一使用 `WidgetLayout` 包裹以继承卡片外壳与标题样式。
若自定义组件未使用它，会出现圆角 / 边框 / 阴影 / 标题样式不一致的情况。

</details>

<details>
<summary><b>可以把它当作博客模板使用吗？</b></summary>

<br/>

可以。项目基于 [Firefly](https://github.com/CuteLeaf/Firefly)（MIT 协议），请 **保留原作者版权声明**；
本站个性化内容（`src/content/`、`src/config/`）请替换为你自己的。

</details>

---

## 13. 项目结构

```text
Blog/
├── src/
│   ├── content/            # 📄 全部内容（Markdown / YAML）
│   ├── content.config.ts   # 内容集合 schema（字段定义）
│   ├── components/         # 布局 / 页面 / 特性组件
│   ├── config/             # 站点、主题、导航、评论、音乐、侧栏等配置
│   ├── pages/              # 页面路由与接口
│   ├── plugins/            # remark / rehype Markdown 插件
│   ├── styles/             # 全局与页面样式
│   ├── utils/  types/  constants/  i18n/
├── scripts/                # 构建 / 建站脚本
├── public/                 # 静态资源（足迹地图、看板娘模型等）
├── admin/                  # 🖥️ Express + TS 可视化管理后台
└── .github/workflows/      # GitHub Actions 自动部署
```

<details>
<summary><b>📂 展开查看 <code>src/</code> 下的关键配置目录</b></summary>

<br/>

```text
src/config/
├── siteConfig.ts            站点信息 · 主色 · 卡片样式
├── navBarConfig.ts          导航栏结构
├── navMenuConfig.ts         顶部菜单节点
├── sidebarConfig.ts         侧边栏组件与排序
├── backgroundWallpaper.ts   壁纸形态 + 磨砂叠加层
├── commentConfig.ts         评论系统
├── musicConfig.ts           音乐播放器
├── footerConfig.ts          页脚
├── weatherConfig.ts         天气组件
├── relationshipConfig.ts    恋爱计时器
├── accessConfig.ts          全站口令
├── analyticsConfig.ts       统计服务
├── coverImageConfig.ts      封面图
├── effectsConfig.ts         动画特效
├── fontConfig.ts            字体
└── pioConfig.ts             看板娘
```

</details>

---

## 14. 技术栈

<div align="center">

<img src="https://skillicons.dev/icons?i=astro,svelte,typescript,tailwind,nodejs,pnpm&theme=dark" alt="tech stack" />

</div>

| 类别 | 技术 |
| --- | --- |
| 框架 | Astro 7 · Svelte 5 |
| 样式 | Tailwind CSS 4 · 原生 CSS 变量主题 |
| 语言 | TypeScript（strict） |
| 搜索 | Pagefind |
| 图标 | 构建期按需内联 `material-symbols` / `fa7` / `mingcute` |
| 图像 | 构建期生成 LQIP 占位图 · Sharp |
| 图表 | Mermaid · PlantUML · KaTeX |
| 工程 | Biome · tsx · Swup（无刷新路由） |
| 后台 | Express 4 + TypeScript |
| 部署 | GitHub Actions → rsync / SSH → Nginx |

---

## 15. 贡献与许可

<div align="center">

### 🌟 如果这个项目对你有帮助，欢迎点亮一颗 Star

[![Star](https://img.shields.io/badge/⭐_Star-LuvGaze%2FBlog-B39DDB?style=for-the-badge&logo=github)](https://github.com/LuvGaze/Blog/stargazers)
[![Fork](https://img.shields.io/badge/🍴_Fork-欢迎贡献-78AB9C?style=for-the-badge&logo=github)](https://github.com/LuvGaze/Blog/fork)

</div>

> [!NOTE]
> 提交代码前请阅读仓库根目录的 [`CONTRIBUTING.md`](https://github.com/LuvGaze/Blog/blob/master/CONTRIBUTING.md)，
> 并遵循 **Biome** 的格式化与 lint 规则（`pnpm lint` / `pnpm format`）。

本项目遵循 [MIT License](https://github.com/LuvGaze/Blog/blob/master/LICENSE) 开源协议：

```text
Copyright (c) 2026 LuvGaze
Copyright (c) 2025 CuteLeaf
Copyright (c) 2024 saicaca
```

<details>
<summary><b>🙏 致谢名单</b></summary>

<br/>

- 🔥 [Firefly](https://github.com/CuteLeaf/Firefly) —— 上游主题（二次开发基础）
- 🎨 [saicaca / Fuwari](https://github.com/saicaca/fuwari) —— 更早的灵感来源
- 📜 [Astro](https://astro.build) · [Svelte](https://svelte.dev) · [Tailwind CSS](https://tailwindcss.com) · [Pagefind](https://pagefind.app)

</details>

---

<div align="center">

<!-- ===== 底部波浪收尾 ===== -->
![footer](https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=160&section=footer&text=Thanks%20For%20Visiting&fontSize=30&fontColor=ffffff&animation=twinkling&fontAlignY=70)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=24&pause=1000&color=52F7BB&center=true&vCenter=true&multiline=true&width=600&height=90&lines=%E6%84%9F%E8%B0%A2%E8%AE%BF%E9%97%AE;Thanks+For+Visiting)](https://git.io/typing-svg)

**[⬆ 返回顶部](#目录)**

</div>
