# 君成时代 Juncheng-AIFilm · 智能影视传媒工坊

**Juncheng-AIFilm-Studio** · 企业品牌、智能影视内容生产流程与商业影像合作展示。

[![Version](https://img.shields.io/badge/version-0.1.0-green.svg)](package.json)
![Static Site](https://img.shields.io/badge/site-static%20single--page-0ea5e9)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=nodedotjs&logoColor=white)
![Tests](https://img.shields.io/badge/tests-26%20passed-10b981)
![No Backend](https://img.shields.io/badge/backend-none-64748b)
![Online](https://img.shields.io/badge/online-xingtian.net-3aa8ff)

[官方网站](https://xingtian.net/) · [生产源审计](SERVER-SYNC.md) · [设计规格](docs/superpowers/specs/2026-05-08-ai-film-company-website-design.md) · [实施计划](docs/superpowers/plans/2026-05-08-ai-film-company-website.md)

---

## 项目简介

北京君成时代科技有限公司（Juncheng Era）的官方网站与数字影像工坊，用于介绍 AI 影视方向、自研影视 Agent 流程、商业影像方案及合作入口。站点是一个无后端依赖的单页静态落地页：面向投资人与合作伙伴快速建立可信度，核心转化目标是「预约 AI 影视能力演示」。

页面以 `src/content.js` 作为唯一内容源，由 `src/render.js` 渲染为语义化 HTML，`src/contact.js` 负责预约表单的必填校验与结果提示。全部文案、资质、流程、方案与匿名案例集中在内容模块中维护，避免在多份页面中重复修改。

> 案例、资质和服务承诺以企业可验证材料为准。示意素材不能替代真实交付证明，表单展示也不意味着已接入邮件或客户系统。

## 核心能力

| 模块 | 说明 |
| --- | --- |
| 首屏定位与转化 | 品牌主张「用自研影视 Agent 流程，驱动商业影像智能化生产」，配 3 / 5 / 30min 三个关键指标与主次 CTA |
| 资质与技术资产 | 网文网、ICP、广电三方向内容产业资质，以及专利布局、软件著作权、国高新申报筹备中；每项注明「以实际证照 / 登记状态为准」 |
| 影视 Agent 流程 | 剧本理解 → 分镜规划 → 影像资产生成 → 剪辑包装 → 交付评估，5 个可审阅节点 |
| 商业影像方案 | 品牌宣传片、广告视觉、虚拟人物内容、短剧 / 短视频矩阵，覆盖受众、交付物与 AI 价值 |
| 匿名项目经验 | 消费品牌、产业园区、教育内容 3 个匿名案例，按目标 / 交付 / 结果组织 |
| 预约演示 | 姓名、公司、联系方式、合作需求 4 字段，前端必填校验与成功提示，支持可访问性状态播报 |
| 视觉与动效 | 品牌浅蓝配色、电影感光带与分镜拼贴、Agent 驾驶舱动效、响应式布局与 `prefers-reduced-motion` 降级 |

## 技术栈

| 分层 | 技术 |
| --- | --- |
| 页面结构 | 原生 HTML5 语义化标签，单页锚点导航 |
| 样式 | 原生 CSS：设计令牌、Grid / Flex 响应式布局、毛玻璃导航、关键帧动效与减弱动效降级 |
| 脚本 | 原生 JavaScript ES Modules，无运行时依赖 |
| 内容模型 | `src/content.js` 单一内容源（公司、导航、首屏、资质、流程、方案、案例、表单） |
| 渲染 | `src/render.js` 纯函数模板 + HTML 转义，便于对内容做结构测试 |
| 表单逻辑 | `src/contact.js` 必填校验、缺失字段提示、成功文案格式化（纯前端） |
| 测试 | Node.js 内置 `node --test` + `node:assert/strict`，4 个测试文件共 26 条测试用例 |
| 本地预览 | Python 3 `http.server`（`npm run serve`，4173 端口） |
| 生产部署 | Nginx 静态托管；无需 Node.js 或数据库 |

## 目录结构

```text
Juncheng-AIFilm-Studio/
├── index.html                 # 文档外壳、SEO 元信息，挂载 #app
├── package.json               # 脚本：test / serve
├── src/
│   ├── content.js             # 全站文案与结构化内容（单一内容源）
│   ├── render.js              # 渲染导航与各区块，内置 HTML 转义
│   ├── contact.js             # 预约表单校验与提示文案
│   ├── main.js                # 启动渲染、绑定表单（依赖可注入，便于测试）
│   └── styles.css             # 设计系统、布局、动效与响应式规则
├── public/assets/             # 品牌 Logo、光带与分镜拼贴、方案示意图
│   └── solutions/             # 四类商业方案的配图
├── tests/                     # 内容合规、渲染结构、表单校验、样式约束测试
├── docs/superpowers/          # 2026-05 设计规格与实施计划
├── SERVER-SYNC.md             # 生产源同步审计与运行数据边界
└── README.md
```

## 快速开始

### 环境要求

- Node.js 18+（推荐 20 LTS / 22+；测试使用内置 `node --test`）
- Python 3（仅用于本地静态预览）
- 无第三方依赖，无需 `npm install`

```sh
npm test        # 运行 26 条内容 / 渲染 / 表单 / 样式测试
npm run serve   # 本地预览：http://127.0.0.1:4173/
```

`npm run serve` 使用 `python3 -m http.server 4173` 托管仓库根目录，`index.html` 通过 ES Modules 直接加载 `src/`，因此无需构建步骤；线上也是同样的静态文件形态。

### 测试覆盖

| 测试文件 | 重点 |
| --- | --- |
| `tests/content.test.mjs` | 公司身份与转化目标、三类资质命名、国高新「筹备中」表述、禁止绝对化宣传用语 |
| `tests/render.test.mjs` | 区块结构与语义、导航 / 首屏 / 方案 / 案例渲染、对抗性 HTML 转义（防注入） |
| `tests/contact.test.mjs` | 必填字段校验、缺失字段文案、成功提示格式化、表单绑定与重置 |
| `tests/styles.test.mjs` | 首屏动效关键帧、`prefers-reduced-motion` 降级、760px 响应式、表单成功 / 错误状态、Logo 与标题比例约束 |

## 生产部署

域名为 `xingtian.net`，由 Nginx 提供静态页面。更新时保留 HTTPS 配置，先备份站点，再检查页面、资源路径、手机布局和联系方式。

1. 直接发布仓库中的静态文件（`index.html`、`src/`、`public/`），无需构建、无需 Node.js 进程、无需业务数据库。
2. 保持 HTTPS 证书与域名配置不变；仓库改名或品牌文案调整不改变线上域名。
3. 服务器无需 Node.js 运行此静态页面；Node.js 仅用于本地测试。
4. 不要向仓库上传证书私钥、内部业务文件或个人联系方式清单。
5. 历史源码和测试保留，便于追溯线上页面来源；生产同步边界见 [SERVER-SYNC.md](SERVER-SYNC.md)。

## 内容审核与注意事项

- **资质表述**：网文网、ICP、广电等以实际证照全称与状态为准；专利与软件著作权按实际授权 / 登记状态标注；国家高新技术企业为申报筹备中，不得写成已认证或已通过。
- **案例合规**：公开案例须经授权。当前 3 个案例均为匿名行业案例，描述的是方案与交付方向，不代表已完成客户项目清单。
- **AI 素材标注**：AI 生成视觉素材用于展示时应避免误导其为真实拍摄或已完成客户项目。
- **宣传用语**：内容测试会拦截「行业第一」「唯一」「已获批」「最强」「最佳」「顶级」「领先」等绝对化表述，新增文案请保持可验证。
- **表单边界**：预约表单只做前端校验并显示确认信息，不会发起网络请求、发送邮件或写入客户系统；如需真实收集线索，应另行接入后端服务，并补充隐私告知与联系方式管理。
- **敏感信息**：仓库不存放证书私钥、内部业务文件、个人联系方式清单或生产日志。

## 许可

本仓库未附开源许可证文件（无 `LICENSE`）。除另有说明外，站点源码、文案、品牌标识与视觉素材版权归北京君成时代科技有限公司所有，未经授权请勿复制、再分发或用于商业用途。页面使用系统字体，不随仓库分发第三方字体文件。

## 沿革与致谢

- 2026-05-08：完成官网设计规格与实施计划（见 `docs/superpowers/`），确立「投资人信任优先 + 预约演示」的单页信息架构。
- 2026-09-08：完成生产源审计，记录仓库与 `xingtian.net` 线上站点的同步边界与运行数据管理约定（见 [SERVER-SYNC.md](SERVER-SYNC.md)）。
- 后续提交完成品牌统一：公司品牌定名「君成时代」，仓库更名为 `Juncheng-AIFilm-Studio`，线上域名保持不变。
- 感谢站点建设过程中使用的系统字体、开源测试工具链与视觉素材协作方。
