# 安宁疗护社工社会心理服务指引手册 (anning-handbook-app)

> 医务社会工作 · 安宁疗护多学科协作实务平台 · 供内部学习与服务参考

<div align="center">

## 🚀 [👉 立即打开网站](https://denghaotiandenghaotian-design.github.io/anning/)

**推荐入口：上方链接直接打开应用，无需任何账号**

[![Live Demo](https://img.shields.io/badge/在线体验-GitHub%20Pages-brightgreen?style=for-the-badge)](https://denghaotiandenghaotian-design.github.io/anning/)
[![备用入口](https://img.shields.io/badge/备用入口-zuc5x9r5tjvwe.space.mcode.cn-blue?style=for-the-badge)](https://zuc5x9r5tjvwe.space.mcode.cn)

</div>

---

[![React](https://img.shields.io/badge/React-18-61dafb)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178c6)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-5-646cff)](https://vitejs.dev)

## 📘 系统构建说明书

> 完整的架构、算法、部署与运维文档见 **[docs/系统构建说明书.md](docs/系统构建说明书.md)**（约 70 KB，21 章）
>
> 涵盖：总体架构 · 4 种题型的评分引擎 · 3 类反向计分算法 · 52 项计分自检 · 双目标部署策略 · 常见故障排查

## ✨ 功能特性

| 模块 | 说明 |
| --- | --- |
| 📖 **9 章实务手册** | 概念辨析、服务模块、社工介入、个案/小组/社区三线工作 + **伦理规范** + 参考来源 |
| 🧰 **20 种评估量表** | SAS · SDS · GAD-7 · PHQ-9 · CES-D-10 · T-DAS · GDS-30 · ICG-19 · AGS · SSRS · UCLA-3 · PDI · KPS · PPS · Barthel · ESAS · NRS · VAS · ZBI · MLQ —— 自动计分 + 解读 + 打印报告 + 关联个案 |
| ⚖️ **伦理规范专章** | 依据表（法律/规章/政策/境外参照）、5 条核心原则、5 类实务议题、伦理守则、议题速查卡 |
| 📚 **实务案例库** | 慢性病终末期老年人个案 · 住院期家属支持小组 · 安宁疗护社区宣教与培训，表格逐格还原，可直接跳转施测 |
| 📂 **个案追踪** | 接案—预估—计划—介入—评估—结案—回访 七阶段流程，全程本地存储 |
| 📝 **互动工作表** | 四道人生、生命回顾、**《我的五个愿望》生前预嘱**、居丧家属小组、死亡焦虑小组 |
| 🔗 **资源中心** | 政策文件 · 地方标准 · 学术文献 · 工作模板 · 推广机构 |
| 💚 **微信登录骨架** | 提供完整 UI 与后端接入文档，可平滑替换为公众号 H5 OAuth |
| 📤 **只读快照分享** | 把个案 / 评估结果编码进 URL，对方浏览器直接查看，无需注册 |
| 🖨 **打印优化** | 每章提供打印模式 + 全站 `@media print` 排版优化 + 量表出处与界值脚注 |

## 🚀 快速开始

```bash
# 安装依赖（推荐 pnpm 或 npm）
npm install

# 本地开发
npm run dev          # → http://localhost:5173

# 生产构建（根路径）
npm run build        # 产物在 dist/

# 生产构建（GitHub Pages 子路径 /anning/）
npx vite build --base="/anning/"

# 预览构建结果
npm run preview

# 量表计分自检（52 项断言）
npx tsx scripts/verify-scoring.mjs
```

## 📁 项目结构

```
anning-handbook-app/
├── index.html                 # 入口 HTML（含标题、字体预连接）
├── package.json
├── vite.config.ts             # Vite 构建配置（@ → ./src 别名）
├── tailwind.config.js         # Tailwind 主题（brand 深绿 / warm 暖米）
├── tsconfig*.json             # TypeScript 配置（strict）
├── docs/
│   └── 系统构建说明书.md        # ★ 完整架构与运维文档
├── scripts/
│   └── verify-scoring.mjs     # ★ 52 项计分断言自检
├── public/                    # 静态资源
│   ├── favicon.svg
│   └── 安宁疗护服务手册4.pdf  # 手册 PDF 原版
└── src/
    ├── App.tsx                # 路由配置（HashRouter，18 条路由）
    ├── main.tsx               # 应用入口
    ├── index.css              # 全局样式 + @media print 打印样式
    ├── site.config.ts         # 标题 / 版本 / 导航树 / PDF 路径
    ├── components/            # 9 个 UI 组件
    │   ├── AppLayout.tsx      # 外壳（侧栏 + 顶栏 + 内容区）
    │   ├── Sidebar.tsx        # 章节导航
    │   ├── TopHeader.tsx      # 顶栏 / 搜索入口
    │   ├── UserMenu.tsx       # 用户登录菜单
    │   ├── SearchCommand.tsx  # Fuse.js 全文模糊搜索
    │   ├── MarkdownContent.tsx # Markdown + GFM 渲染
    │   ├── TableOfContents.tsx # 右栏目录
    │   ├── ReadingProgress.tsx # 阅读进度条
    │   └── ShareDialog.tsx    # 分享对话框（含二维码）
    ├── content/               # 11 个章节 Markdown 正文
    │   ├── ch01.md ~ ch09.md  # 九章正文（ch09 = 伦理规范）
    │   ├── references.md      # 附录：参考来源
    │   └── afterword.md       # 结语
    ├── lib/                   # 领域层
    │   ├── assessments.ts     # ★ 20 种量表题目 + 计分（882 行）
    │   ├── cases.ts           # 个案 CRUD + localStorage
    │   ├── share.ts           # 快照 base64url 编码 / 解码
    │   ├── auth.ts            # 会话管理 + 微信登录骨架
    │   ├── resources.ts       # 资源中心数据
    │   ├── bookmarks.ts       # 书签管理
    │   ├── content.ts         # 章节正文加载 + 检索索引
    │   ├── theme.ts           # 主题切换
    │   └── toc.ts             # 章节目录抽取
    └── pages/                 # 18 个页面
        ├── HomePage.tsx
        ├── DocPage.tsx        # 章节详情
        ├── PrintPage.tsx      # 打印视图
        ├── ToolsHub.tsx       # 量表工具箱首页
        ├── ToolRunner.tsx     # ★ 施测运行器（4 种题型）
        ├── CasesPage.tsx      # 个案列表
        ├── NewCasePage.tsx    # 新建个案
        ├── CaseDetailPage.tsx # 个案详情
        ├── CaseStudiesPage.tsx # ★ 实务案例库（3 案例）
        ├── WorksheetsHub.tsx
        ├── FourSentencesWorksheet.tsx
        ├── LifeReviewWorksheet.tsx
        ├── FiveWishesWorksheet.tsx   # 我的五个愿望（生前预嘱）
        ├── GroupBereavedWorksheet.tsx
        ├── GroupDeathAnxietyWorksheet.tsx
        ├── SharePage.tsx      # 只读快照视图
        └── LoginPage.tsx      # 登录页
```

## 📊 评估量表一览

| 量表 | 题数 | 选项 | 反向计分 | 备注 |
| --- | --- | --- | --- | --- |
| SAS | 20 | 1—4 | 5,9,13,17,19 | 标准分 = 粗分 × 1.25 |
| SDS | 20 | 1—4 | 2,5,6,11,12,14,16,17,18,20 | 第 19 题 ≥3 必须评估自杀风险 |
| GAD-7 | 7 | 0—3 | — | |
| PHQ-9 | 9 | 0—3 | — | 第 9 题 ≥1 必须评估安全风险 |
| CES-D-10 | 10 | 0—3 | 5,8 | ≥10 提示抑郁风险 |
| T-DAS | 15 | 是/否 | 2,3,5,6,7,10,12,13,15 | 0—15 分 |
| GDS-30 | 30 | 是/否 | 1,5,7,11,13,19,23 | 30 题互不重复 |
| ICG-19 | 19 | 0—4 | — | ≥25 提示延长哀伤高风险 |
| AGS | 27 | 1—5 | — | **无统一临界值**，仅供前后对比 |
| SSRS | 10 | 逐题 4 选 | — | 客观/主观/利用度三维度 |
| UCLA-3 | 3 | 1—3 | — | ≥6 判定存在孤独感 |
| PDI | 12 | 1—5 | — | 分数越高尊严困扰越重 |
| KPS | 11 等级 | 单选 | — | ≤70 为服务准入参照 |
| PPS | 5×11 矩阵 | 选行 | — | ≤50% 为服务准入参照 |
| Barthel | 10 | 逐题 0/5/10/15 | — | 100 自理 / ≤40 重度依赖 |
| ESAS | 10 | 0—10 | — | 前 9 项为症状总分 |
| NRS | 1 | 0—10 | — | 1—3 轻 / 4—6 中 / 7—10 重 |
| VAS | 1 | 0—100mm | — | 触屏 / 鼠标 / 键盘均可操作 |
| ZBI | 22 | 0—4 | — | 个人负担 + 角色负担两维度 |
| MLQ | 9 | 1—7 | 2（仅 MLQ-P） | MLQ-S 满分 28 / MLQ-P 满分 35 |

> ⚠️ 量表结果为**筛查工具，不能替代专业诊断**。中重度得分建议转介心理/精神科评估。

## 🔐 接入真实微信登录

当前 `src/lib/auth.ts` 中的 `signInWeChat()` 是静态前端占位实现。要替换为真实的微信公众号 H5 授权：

1. **注册服务号 / 网站应用**
   - 微信公众号：https://mp.weixin.qq.com
   - 开放平台：https://open.weixin.qq.com → "网站应用"
2. **配置授权回调域名**为部署域名（`denghaotiandenghaotian-design.github.io`）
3. **后端实现**（必须）：
   ```
   GET  /api/wechat/oauth     → 返回微信授权 URL
   GET  /api/wechat/callback  → 接收 code，换取 access_token + 用户信息，颁发 JWT
   GET  /api/me               → 校验 JWT，返回当前用户
   ```
4. **修改前端**：把 `signInWeChat()` 改为读取 cookie 或调用 `/api/me`
   - 完整接入说明见 `src/lib/auth.ts` 末尾注释

⚠️ **AppSecret 绝不能放在前端**（会被反编译拿走）。纯静态前端无法完成"code → access_token"兑换，必须有后端。

## 🔐 隐私与数据安全

| 位置 | 存储方式 | 上传？ |
| --- | --- | --- |
| 个案档案 | 浏览器 localStorage | ❌ 永不上传 |
| 量表结果 | 浏览器 localStorage | ❌ 永不上传 |
| 工作表草稿 | 浏览器 localStorage | ❌ 永不上传 |
| 登录会话 | 浏览器 localStorage | ❌ 永不上传 |
| 分享快照 | 编码到 URL hash | ❌ 仅在 URL 中传递，hash 不会发送到服务器 |

个案档案使用**编号 + 匿名化**字段（`code`），不建议写入真实姓名，用于教学/研究/手册编写前须匿名化处理。

**生产环境对接后端时**：请评估是否需要把 localStorage 数据迁移到服务端加密存储，并遵循《个人信息保护法》《医疗机构病历管理规定》等。

## 📜 政策与学术依据

本平台内容引自：

- 《安宁疗护实践指南（2025 年版）》（国卫办医政函〔2025〕332 号）
- 《安宁疗护中心基本标准（试行）》（国卫医发〔2017〕7 号）
- 《老年安宁疗护病区设置标准》（WS/T 844—2024）
- 深圳市地方标准 DB4403/T 521—2024《安宁疗护社会工作服务指南》
- 《上海市安宁疗护服务规范》（沪卫基层〔2020〕9 号）
- 《深圳经济特区医疗条例》（2023 年施行）第七十八条（生前预嘱入法）
- 台湾地区《安宁缓和医疗条例》《病人自主权利法》
- 《安宁疗护社会工作服务指南》附录 D（C-AGS 预期性悲伤量表中文版）
- WHO Palliative Care Fact Sheet (2020)
- 周燕雯 ADAPTS 哀伤评估与干预配对模式、E-CARE 框架等学术文献

完整参考文献见 `src/content/references.md`。

## 🛠 技术栈

- **React 18** + **TypeScript 5**（strict） + **Vite 5**
- **Tailwind CSS 3**（深绿 brand 主题，温馨暖米底色）
- **React Router 6**（HashRouter，便于静态部署与子路径兼容）
- **Fuse.js**（全文模糊搜索）
- **react-markdown** + **remark-gfm**（Markdown + 表格渲染）
- **qrcode.react**（分享二维码）
- **零后端**：全部数据存 localStorage，分享走 URL hash

## 🚢 部署

本项目构建产物为纯静态文件（`dist/`），可部署到任何静态托管服务。

```bash
# 根路径部署
npm run build

# 子路径部署（GitHub Pages /anning/）
npx vite build --base="/anning/"
```

| 目标 | URL | base |
| --- | --- | --- |
| GitHub Pages（主线） | `https://denghaotiandenghaotian-design.github.io/anning/` | `/anning/` |
| mcode.cn（备用） | `https://zuc5x9r5tjvwe.space.mcode.cn` | `/` |

> ⚠️ 由于使用 React Router 的 hash 模式（`#/...`），无需配置 SPA fallback。
>
> 📌 子路径部署注意：静态资源路径必须用 `${import.meta.env.BASE_URL}`，路由跳转必须用 `navigate()`（不能 `window.location.href`）。

## 📄 许可证

MIT License © 2026 本平台编写组

## 🙏 致谢

感谢所有在安宁疗护道路上探索与实践的同行者。本平台将随政策发展与实务积累持续修订完善。
