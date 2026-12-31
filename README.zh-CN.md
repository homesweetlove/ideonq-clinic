<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <strong>简体中文</strong> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# IDEONQ Clinic — 诊所挂号、候诊队列与预约日程管理 UI 演示 (Clinic Management UI Showcase)

这是一个**离线静态网页演示**，展示诊所挂号与候诊队列、预约与诊室日程、示例病历以及员工运营核对清单流程。它是一个无依赖的原生 JavaScript **诊所管理 UI 原型**，所有交互都保留在浏览器内存中，并且只使用合成数据。

<p>
  <a href="https://github.com/homesweetlove/ideonq-clinic/actions/workflows/verify.yml"><img src="https://github.com/homesweetlove/ideonq-clinic/actions/workflows/verify.yml/badge.svg" alt="Verify public showcase"></a>
  <a href="https://ideonq-clinic.vercel.app"><img src="https://img.shields.io/badge/demo-Vercel-000000?logo=vercel&logoColor=white" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/Node.js-%3E%3D20-339933?logo=node.js&logoColor=white" alt="Node.js 20 or newer">
  <img src="https://img.shields.io/badge/JavaScript-vanilla%20ES%20modules-F7DF1E?logo=javascript&logoColor=black" alt="Vanilla JavaScript ES modules">
  <img src="https://img.shields.io/badge/dependencies-none-blue" alt="No external dependencies">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License"></a>
</p>

![ideonq-clinic demo](docs/demo.gif)

[**▶ 打开交互式网页演示**](https://ideonq-clinic.vercel.app)

> **Public demonstration only.** Every person, record, schedule, clinic, and event shown here is invented. This repository contains **no production backend, real health records, authentication system, database schema, credentials, or deployment configuration.**

IDEONQ Clinic Public Showcase 是一个独立的静态网页演示，用于介绍 IDEONQ Clinic 的产品方向和界面流程。它不是公开真实医疗机构运营系统、也不是使用真实患者信息的项目。

**[打开交互式网页演示](https://ideonq-clinic.vercel.app)** — 包含四步引导流程、响应式布局和合成病历抽屉。

- 没有 API 调用、登录、Cookie、分析、浏览器存储或外部依赖。
- 所有示例患者、预约和诊所名称都明确为虚构。
- 更改保留在内存中，刷新后会重置。
- 切换角色只会改变演示界面；它并不实现授权。
- **不包含**私有临床后端、源码历史、数据库迁移、凭据和运维配置。

### Features

- **仪表盘** — 挂号、候诊、就诊中、已完成的计数，以及诊室 1、2、3 的状态
- **挂号 · 候诊队列** — 候诊中 / 就诊中 / 已完成看板。可按患者姓名、挂号代码、诊室搜索，并进行呼叫和完成处理
- **状态流转** — `대기 중`（候诊中）→ `호출`（呼叫）→ `완료`（已完成）。已完成的挂号不能通过此演示操作重新打开
- **添加虚拟挂号** — 将带有 `DEMO-P-` 代码的虚拟患者加入候诊队列
- **预约 · 诊室日程** — 只读时间线。显示到达、预约状态和诊室分配。不会创建真实预约
- **示例病历** — 从就诊列表打开只读的示例病历详情面板。不含个人信息、诊断、处方或真实诊疗记录
- **运营核对清单** — 切换 4 个虚拟运营项目后，进度会更新
- **四步引导演示** — 登记虚拟挂号 → 呼叫至诊室 → 打开示例病历 → 完成处理
- **角色切换（UI 模拟）** — 管理员、医生、挂号员。只会改变可见菜单，并不是权限检查
- **响应式布局** — 适配屏幕尺寸的布局、移动端菜单和详情面板

| 角色 | 可见界面 |
| --- | --- |
| 管理员 | 仪表盘、挂号 · 候诊、预约 · 日程、诊疗工作、运营检查 |
| 医生 | 仪表盘、预约 · 日程、诊疗工作 |
| 挂号员 | 仪表盘、挂号 · 候诊、预约 · 日程、运营检查 |

所有操作只在浏览器内存中进行，刷新后会重置。演示源码没有服务器请求、Cookie 或本地存储，公开范围测试会拦截 `fetch`、`XMLHttpRequest`、`WebSocket`、外部 URL、`localStorage` 和 `sessionStorage`。角色切换是 **UI 模拟，而不是安全授权实现**。

### Workflow

```mermaid
flowchart LR
    A[登记虚拟挂号] --> B[候诊中]
    B --> C[呼叫]
    C --> D[查看示例病历]
    D --> E[已完成]
```

```mermaid
flowchart TD
    A[Browser demo] --> B[UI views]
    B --> C[In-memory model]
    C --> D[Synthetic fixtures]
```

引导演示只在浏览器内走完上述挂号流程。下方结构图仅描述此公开演示，并不是部署拓扑或私有后端。

### Quickstart

需要 Node.js 20 或更高版本。不会安装外部软件包。

```bash
npm run serve
```

在浏览器中打开 `http://127.0.0.1:4173`。`tools/serve.mjs` 只提供 `demo/`，并绑定到 `127.0.0.1:4173`。如果只想查看演示文件，也可以用静态网页服务器提供 `demo/index.html`。

```bash
npm test
```

`node --test tests/*.test.mjs` 会检查合成数据、状态流转、搜索、按角色显示的菜单以及公开范围边界。GitHub Actions 的 `Verify public showcase` 会在 push 和 pull request 时使用 Node.js 22 运行 `npm test`。

### Tech Stack

| 领域 | 使用技术 |
| --- | --- |
| UI | HTML, CSS, vanilla JavaScript ES modules |
| 状态 | 浏览器内存中的合成数据 (`demo/model.mjs`, `demo/sample-data.mjs`) |
| 图标 | 仓库内包含的 Lucide SVG (`demo/icons.mjs`) |
| 本地服务器 | Node.js `http` (`tools/serve.mjs`)，无外部软件包 |
| 测试 | Node.js 内置测试运行器 |
| CI | GitHub Actions, Node.js 22 |
| 公开演示 | [ideonq-clinic.vercel.app](https://ideonq-clinic.vercel.app) |

### Repository Structure

```text
.
├── .github/workflows/verify.yml   # 在 push 和 pull request 时运行 npm test
├── demo/
│   ├── index.html                 # 文档外壳
│   ├── app.mjs                    # 渲染与交互
│   ├── model.mjs                  # 内存状态、筛选、状态变更
│   ├── sample-data.mjs            # 虚构夹具数据
│   ├── icons.mjs                  # 自包含的 Lucide SVG 图标
│   └── styles.css                 # 响应式布局
├── docs/
│   ├── ARCHITECTURE.md
│   └── PUBLIC-SCOPE.md
├── tests/
│   ├── model.test.mjs
│   └── public-scope.test.mjs
├── tools/serve.mjs                # 在 127.0.0.1:4173 提供 demo/ 的静态服务器
├── package.json
├── LICENSE
├── SECURITY.md
└── THIRD_PARTY.md
```

### 项目范围

| 包含 | 不包含 |
| --- | --- |
| 独立的 HTML/CSS/JavaScript UI | 原始私有 Flutter 应用的完整源码 |
| 合成数据与本地交互 | 认证、授权以及医疗信息加密实现 |
| 界面流程与技术文档 | API 服务器、PostgreSQL、迁移 |
| 自动化测试、静态文件 | 备份与恢复、运维基础设施、机密信息 |

此演示是用于说明产品**业务流程和界面的精简版本**。不得用于撰写真实诊疗记录、处理个人信息、运营医疗机构、证明安全等级或部署正式服务。

公开/非公开分离原则见[公开范围](docs/PUBLIC-SCOPE.md)，简化结构见[架构](docs/ARCHITECTURE.md)。
图标许可声明见 [THIRD_PARTY.md](THIRD_PARTY.md)。安全与隐私说明见 [SECURITY.md](SECURITY.md)。

运行 `npm run serve`，打开 `http://127.0.0.1:4173`，并运行 `npm test` 执行本地测试套件（Node.js 20+）。

**这不是医疗器械、电子病历系统或可用于生产的诊所解决方案。** 请勿将其用于患者数据或临床决策。

### License

**仅本演示仓库中的代码**可按 [MIT License](LICENSE) 使用。IDEONQ 名称及识别标识并未作为商标授予。本许可不覆盖任何单独的私有 IDEONQ 仓库或第三方代码。
