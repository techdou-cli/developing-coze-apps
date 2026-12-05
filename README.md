# developing-coze-apps

<!-- techdou-show:begin -->

[English](README.en.md)

![Coze Coding 应用开发 项目配图](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

为 Coze Coding（扣子编程）应用规划架构、审查开发和生产配置，并按清单完成部署验收。需要把网站嵌入外部页面时，也可生成单 HTML 文件。Agent 入口见 [SKILL.md](SKILL.md)。

## 核心能力

- 判断任务应由 Coze Coding 项目、普通 Coze Agent、Workflow、Plugin、知识库或项目代码负责。业务校验、权限和事务放在后端，文件放在对象存储，可复用流程注明输入输出。
- 在开发持久化功能之前，建立开发（DEV）和生产（PROD）环境矩阵，逐项核对数据库、鉴权、对象存储、密钥、域名和第三方接口的归属与隔离情况。
- 审查密钥泄露、环境串用、迁移、管理员初始化和上线验收，按实际部署目标验证数据和资源。
- 为合适的静态构建生成单 HTML，或用 iframe 封装已部署的 Web 应用。从 v0.5.0 起默认输出为 `delivery/index.single.html`。需要沿用旧路径时，可显式使用 `--out dist/index.single.html`。

## 安装

将技能放到宿主支持的技能目录，例如 Claude Code 的 `~/.claude/skills/developing-coze-apps/`，或 Codex 等宿主使用的 `~/.agents/skills/developing-coze-apps/`。

```bash
git clone https://github.com/techdou-cli/developing-coze-apps.git ~/.agents/skills/developing-coze-apps
```

审计和打包脚本使用 Python 3。实际部署使用当前环境里的 Coze 工具与账户权限。执行前查看 `coze --version`、`coze code --help` 和相关子命令帮助，按[官方与实测证据表](docs/official-evidence-map.md)核对平台行为。模型、配额和集成可用性以项目所在环境为准。

## 推荐使用方式

| 场景 | 给 Agent 的任务 |
| --- | --- |
| 新建全栈项目 | 先确定 Coze 层和资源归属，建立 DEV/PROD 矩阵，再设计持久化、迁移和上线交接 |
| 部署生产 | 审计项目和环境，核对生产数据库、鉴权、存储和配置，迁移后发布并冒烟测试 |
| 排查开发正常、生产异常 | 核对 `.env.local`、平台注入变量、浏览器构建变量、生产资源绑定、迁移状态和初始化 |
| 单 HTML / iframe | 判断静态内联或部署 URL 封装是否合适，检查 HTTPS、嵌入策略、Cookie 和移动端表现 |

## DEV 与 PROD

数据库结构用版本化迁移推进，可重复执行的非敏感参考数据单独维护。测试用户、开发业务数据和生成资产默认留在 DEV。确需将开发数据复制到生产时，需要明确授权和经过审查的清单。破坏性迁移要先准备备份及回滚方案。

数据库里保存文件 ID 或对象键，读取时生成临时签名 URL。确认生产桶实际存在所需对象。需要把资产带到生产时，按显式清单复制并核对内容。

| 配置分类 | 使用原则 |
| --- | --- |
| `platform_injected` | 包括经确认的平台注入变量。先查部署环境和变量归属，再配置 |
| `app_private` | 应用服务端密钥，按环境独立配置 |
| `client_public` | 浏览器可见，例如 `NEXT_PUBLIC_*`。只存允许公开的值 |
| `local_only` | 本地开发配置，例如 `.env.local`。通过 Git 忽略规则隔离 |

生产变量在部署环境配置，分别验证构建时和运行时的值。缺少服务端权限配置时应明确报错。生产管理员的初始化流程由项目定义，应具备明确入口、身份验证、可重试和审计记录，并在基础设施验收后执行。

## 生产部署

1. 冻结准备发布的提交或构建，确认发布授权，核对生产数据库、鉴权、对象存储和环境变量。
2. 以迁移更新生产结构，记录版本和结果。保持开发业务数据同步关闭，除非上线方案已明确授权该步骤。
3. 部署指定版本，测试健康检查、鉴权、数据读写、存储上传和删除、AI 路由、运行时配置与权限。需要嵌入时一并核对浏览器策略。
4. 如项目需要，再执行首位管理员初始化，随后按项目设计收紧入口或轮换临时凭证。
5. 记录验证证据、遗留问题和回滚办法，完成生产交接。

## 单 HTML 与嵌入

能独立运行的静态前端可以尝试内联资源。带数据库、鉴权或 API 的应用继续部署在服务端，单 HTML 用 iframe 载入它的 URL。交付时注明页面是否自包含、是否依赖网络，以及嵌入所需的权限。验证 HTTPS、Content Security Policy、`X-Frame-Options`、Cookie 和移动端交互。

[模式选择](docs/single-html-mode-selection.md)、[模板目录](templates/single-html/catalog.md)和[打包示例](examples/single-html-embed-workflow.md)给出了 `scripts/single_html_tool.py` 的用法。[交互式教学应用案例](examples/interactive-teaching-html.md)展示了静态原型、交互、素材和可选 AI 讲解的分工。[示例验证记录](examples/single-html-demo/VALIDATION.md)记录了 iframe 封装的本地检查，以及仍需在浏览器里验证的条件。

## 审计工具

从技能仓库运行以下示例，将审计目标 `.` 换成实际项目路径。在目标项目目录使用已安装的技能时，可把脚本路径换成绝对路径。

```bash
python scripts/coze_project_audit.py . --format md --strict
python scripts/coze_env_audit.py . --format md --strict
python scripts/check_supabase_consistency.py
python scripts/validate_skill_package.py .
```

前两条审查项目、环境和初始化边界，覆盖私有 env 文件、客户端密钥、默认管理员、静默降级、跨环境数据同步、临时 URL 和迁移口径。Supabase 一致性检查用于比对本地和已部署实例，指定或自动识别部署 URL 时可能访问该站点。最后一条检查技能包结构与引用。

## 关键文档

- [环境隔离](docs/environment-separation.md)、[变量治理](docs/environment-variables.md)和[数据库及对象存储生命周期](docs/database-storage-lifecycle.md)。
- [生产部署](docs/production-deployment.md)、[管理员初始化](docs/auth-bootstrap-patterns.md)和 [Relay Studio 实战复盘](examples/relay-studio-dev-prod-hardening.md)。
- 技术参考提供 [Markdown](reference/Coze开发与生产环境技术参考-v2.0.md)和 [PDF](reference/Coze开发与生产环境技术参考-v2.0.pdf)。[官方与实测证据表](docs/official-evidence-map.md)标出了平台资料、实测和项目案例的适用范围。

## 模板与仓库内容

- 规划阶段使用[架构蓝图](templates/architecture-blueprint.md)、[环境矩阵](templates/environment-matrix.md)、[分阶段提示词](templates/coze-build-prompts.md)和[工作流契约](templates/workflow-contract.md)。
- 上线时使用[生产就绪清单](templates/production-readiness-checklist.md)和[生产交接模板](templates/production-handoff.md)。交付嵌入页时可用[单 HTML 模板](templates/single-html/)。
- [scripts/](scripts/)提供工具，[evals/](evals/)收录评估用例，[examples/](examples/)收录项目示例。发布版本见 [VERSION](VERSION)，更新历史见 [CHANGELOG.md](CHANGELOG.md)。

## 本地文件与发布范围

生产凭证、私有环境配置、内部设计稿、开发状态和交付产物保存在本机。公开示例配置使用占位值。项目私有资料可放在 `docs/internal/` 或 `docs-private/`。

## 许可

[MIT](LICENSE)
