# 2025-07 来时路：`my-portfolio` 工程化网关与个人知识站复盘

> **归档日期**：2026-12-17
> **项目原路径**：`/Users/jojo/my-portfolio`（原体积 408.54 MB → 核心精华仅 5.7 MB）
> **开发周期**：2025-06-06 至 2025-07-11
> **GitHub 个人仓库**：`git@github.com-personal:jjJollyCoder/myLearningNotes.git`
> **配套视觉留存档案**：`my-portfolio_项目复盘与视觉留存档案.html`（单文件免端口 1:1 交互重现三大子系统）

---

## 🌱 来时路感悟：从“写单个页面”迈向“系统工程化与知识资产化”

如果说上一个项目 `myFlaskProject` 是我**“把散落在各处的文字信息，用代码结构化记录并做成 Web 页面”**的起点，那么 `my-portfolio` 就是我**“从写单个脚本/单页面，迈向系统架构工程化（Nginx 反向代理网关、Docker Compose 多容器编排、MkDocs 静态文档站、GitHub Actions CI/CD 自动部署、以及配置驱动的账单分类系统）”**的关键跃迁。

在这个项目里，我不再满足于“代码能在本地跑起来”，而是开始思考：
1. **如何把多个独立项目（团队平台、儿童启蒙墙、个人知识站）收敛到一个统一的导航门户下？**
2. **如何把踩过的坑沉淀成可检索、可自动发布到 GitHub Pages 的技术文档站？**
3. **如何把硬编码的 `if-else` 脚本，抽象成“外部 JSON 规则集 + 模块化处理”的工程架构？**

---

## 🔍 项目全貌 6 大核心复盘问答

### 1. 这是个什么项目？（背景与定位）
这是一个在 **2025年6月中旬至7月11日** 期间搭建的 **“个人项目总门户 + MkDocs 技术知识站 + 账单分类与 Radar API 实验场”**（一个三合一的父级工程目录）。
它内部包含 **3 个子系统**：
1. **`nginx/` + `docker-compose.yml`**：统一入口导航页（响应式渐变卡片门户）与 Nginx 反向代理网关（监听 `80` 端口）；
2. **`myLearningNotes/`**：基于 **MkDocs (Material 主题)** 搭建的个人技术文档与成长反思知识站（共 7 大专栏、22 篇非空实战笔记）；
3. **`API/`**：2025-06-19 独立出来尝试攻克 Radar Bearer Token 接口与 **Chart.js** 图表可视化的 Flask 微服务原型。

---

### 2. 当时做了什么研究？产出了什么成果？

| 模块 / 研究方向 | 具体实现的成果 | 对应核心文件 |
| :--- | :--- | :--- |
| **① 统一入口门户与 Nginx 反向代理编排** | 手写了响应式渐变卡片门户首页（含「👶 孩子启蒙学习墙 `/kidwall/`」、「📚 个人知识库 `/knowledge/`」、「📝 笔记管理 `/notes/`」、「👥 团队协作平台 `/members`」四个入口），并用 `docker-compose.yml` + `nginx/default.conf` 将不同容器端口（3000/5001/8000）统一映射到 `localhost:80` 子路径下。 | `nginx/html/index.html:1-184`<br>`nginx/default.conf:1-45`<br>`docker-compose.yml:1-61` |
| **② MkDocs 个人技术笔记站与 CI/CD 自动发布** | 用 `mkdocs-material` 搭建了包含 **7 大专栏、22 篇实战笔记** 的静态文档网站（已生成完整 `site/` 静态站），并打通了 `.github/workflows/deploy.yml`，实现 `git push` 后通过 GitHub Actions (`peaceiris/actions-gh-pages@v4` + `DEPLOY_KEY`) 自动构建发布到线上 `gh-pages` 分支。 | `myLearningNotes/mkdocs.yml:1-46`<br>`myLearningNotes/.github/workflows/deploy.yml:1-34` |
| **③ 支付宝/微信/信用卡「多平台账单自动分类器」研究** | 在 `myLearningNotes/debug.md` 中完整记录了 **2025-07-03 至 07-11** 连续 9 天的账单分类器研发日志：攻克了支付宝跳过前 24 行、微信跳过前 16 行 CSV 表头乱码问题，设计了 `优先规则 → 次级规则` 的外部 JSON 字典、微信转账备注分词清洗及“吃喝/育儿/医疗/报销”双层标签体系。 | `myLearningNotes/debug.md:1-192`<br>`myLearningNotes/docs/notes/model-training-journey.md:15-146` |
| **④ Radar API 客户端与 Chart.js 可视化面板** | 编写了携带 `Authorization: Bearer {token}` 请求头的 `radar_client.py`，以及带关键词/状态/Domain 筛选的 Radar 管理面板和基于 **Chart.js** 的状态饼图 + Domain 柱状图页面。 | `API/radar_client.py:6-15`<br>`API/templates/radar.html:1-82`<br>`API/templates/radar_charts.html:1-43` |
| **⑤ 工程化认知跃迁长文沉淀** | 写下了近 2 万字的深度复盘《我的 Python 项目开发阶段性认知感悟》，深刻总结了：为什么要用 `.sh` 封装参数、函数/类封装的本质、“从0建项目心中有图 vs 进 Siri 大型项目调试如进迷宫”的差异，以及 API 背后 SSO/OAuth/Cookie 认证机制的突破路径。 | `myLearningNotes/docs/notes/my-python-reflection.md:1-396` |

---

### 3. 后来为什么搁置了？
最后一次操作定格在 **2025-07-11 17:37**（将 `myLearningNotes` 打包成 `.zip` 的那一刻），搁置原因有三条主线：
1. **多容器 Nginx 反向代理在本地过重**：为了看个笔记或启蒙墙还要起 Docker Desktop + 3 个容器（Nginx + MkDocs + Flask），而且 MkDocs 子路径 `/knowledge/` 的静态资源重写（rewrite）容易踩坑，后来发现直接用本地文件夹（`myKnowledge`）+ 独立静态 HTML 页面远比维护 Docker 网关省心；
2. **账单分类进化为更成熟的体系**：7月中旬在研究完支付宝/微信 CSV 规则分类后，发现手写正则维护成本高，后续演进成了 **FMS (Financial Momentum System)** 财务体系与 AI 辅助分析；
3. **知识库载体迁移**：`myLearningNotes` 里的 MkDocs 架构虽然发到了 GitHub Pages，但日常随手记还要 `mkdocs build` 略显繁琐，后来全面转向了日常高频使用的 `/Users/jojo/myKnowledge` 目录。

---

### 4. 对以后的意义 & 沉淀了什么高价值内容？未来还会用吗？
- **未来是否还会运行原服务**：外层 `docker-compose` 和 `API/` 已无需再跑，但其中的 **4 项核心知识资产** 极具长期参考价值：
  1. **`myLearningNotes/docs/notes/my-python-reflection.md`（19KB 工程思维长文）**：记录了从脚本开发者向工程化思维跃迁的真实心路，以及制定的《半年进阶技能地图（API/Flaky Test/日志分析/账单分类/Flask/MkDocs）》；
  2. **`myLearningNotes/debug.md`（2025.07.03–07.11 账单分类 9 天攻关全记录）**：总结的“支付宝跳 24 行、微信跳 16 行、微信转账备注结合方向分类、标签归一规则”是处理个人/家庭财务数据的宝贵经验；
  3. **`myLearningNotes/docs/deployment/github-pages-mkdocs-deployment-case.md`（排错实战案例）**：完整记录了 GitHub Actions 部署 MkDocs 时解决权限冲突与 `DEPLOY_KEY` 配置的闭环过程；
  4. **`nginx/html/index.html`（个人项目总门户导航页）**：清爽的 CSS 渐变卡片式导航页源码。

---

### 5. GitHub 备份与本地归档状态
- **子目录 `myLearningNotes/` 已 100% 同步 GitHub**：对应个人仓库 `git@github.com-personal:jjJollyCoder/myLearningNotes.git`（包含 `main` 与线上发布的 `gh-pages` 分支）。
- **外层独有资产归档**：已将原本未上云的外层 `nginx/`、`docker-compose.yml`、`API/` 以及本复盘文档、单文件视觉留存档案（`my-portfolio_项目复盘与视觉留存档案.html`）完整归档至 `/Users/jojo/myKnowledge/06_经验沉淀/my-portfolio_来时路归档/`，并将复盘文档同步推送至 `myLearningNotes` 个人 GitHub 仓库。

---

### 6. 体积拆解与瘦身清单（408.5 MB → 5.7 MB，立省 98.5%）

| 内部路径 | 占用空间 | 占比 | 诊断与处理建议 |
| :--- | :--- | :--- | :--- |
| `venv/` (外层虚拟环境) | **199.6 MB** | 48.9% | ❌ **纯冗余**，可安全清理 |
| `myLearningNotes/venv/` (MkDocs 虚拟环境) | **135.7 MB** | 33.2% | ❌ **纯冗余**，可安全清理 |
| `myLearningNotes.zip` (7月11日打的重复包) | **47.3 MB** | 11.6% | ❌ **套娃重复包**（含 135M venv），可安全清理 |
| `API/venv/` (API 子目录虚拟环境) | **20.2 MB** | 4.9% | ❌ **纯冗余**，可安全清理 |
| **核心代码 + 22 篇笔记 + 门户页 + 静态站** | **5.7 MB** | **1.4%** | ✅ **100% 精华资产**，已完整归档至 `myKnowledge` |
