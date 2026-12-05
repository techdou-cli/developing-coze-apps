# developing-coze-apps

<!-- techdou-show:begin -->

[简体中文](README.md)

![Coze Coding 应用开发 project illustration](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

Plan a Coze Coding application, review its development and production configuration, and verify a production release. The skill also packages suitable sites for embedding as a single HTML file. See [SKILL.md](SKILL.md) for the agent workflow.

## Capabilities

- Decide what belongs in a Coze Coding project, a standard Coze Agent, a Workflow, a Plugin, a knowledge base, or application code. Route validation, permissions, and transactions to the backend. Put files in object storage and document input and output contracts for reusable workflows.
- Before implementing persistent features, build a development (DEV) and production (PROD) environment matrix for databases, authentication, object storage, secrets, domains, and external APIs. Check which resources are owned or shared by each environment.
- Review for exposed secrets, cross-environment configuration, migration gaps, unsafe administrator initialization, and missing release checks.
- Inline a suitable static build or wrap a deployed site in an iframe. As of v0.5.0, the default output is `delivery/index.single.html`. Pass `--out dist/index.single.html` to use the older location.

## Installation

Place the skill in a directory supported by your host, such as `~/.claude/skills/developing-coze-apps/` for Claude Code or `~/.agents/skills/developing-coze-apps/` for Codex and other supported hosts.

```bash
git clone https://github.com/techdou-cli/developing-coze-apps.git ~/.agents/skills/developing-coze-apps
```

The audit and packaging scripts use Python 3. Deployment uses the Coze tooling and account permissions available in the target environment. Check `coze --version`, `coze code --help`, and the relevant subcommand help before issuing deployment commands. Use the [official and empirical evidence map](docs/official-evidence-map.md) to verify platform behavior. Model access, quotas, and integrations depend on the workspace.

## Usage

| Scenario | Task for the agent |
| --- | --- |
| Start a full-stack project | Choose the Coze layer, map resource ownership, and build a DEV/PROD matrix before designing persistence, migrations, and handoff |
| Deploy to production | Audit the project and environment, verify production database, auth, storage, and settings, then migrate, deploy, and smoke-test |
| DEV works and PROD fails | Review `.env.local`, platform-injected variables, browser build settings, production bindings, migration state, and initialization |
| Deliver a single HTML file or iframe | Choose an inline static bundle or a deployed URL wrapper, then verify HTTPS, frame policy, cookies, and mobile behavior |

## DEV and PROD

Apply schema changes through versioned migrations. Keep repeatable, non-sensitive reference data in separate seed scripts. Test users, ordinary development records, and generated assets stay in DEV by default. Moving them to production requires explicit authorization and a reviewed allowlist. Plan backups and rollback for destructive migrations.

Store file IDs or object keys in the database. Generate signed URLs on read. Verify that needed objects exist in the production bucket, and use an explicit asset list for any promotion and subsequent verification.

| Variable class | Treatment |
| --- | --- |
| `platform_injected` | Verify variable ownership and injection in the deployment environment |
| `app_private` | Server-side secrets configured separately in each environment |
| `client_public` | Browser-visible values, such as `NEXT_PUBLIC_*`. Allow only values intended for public exposure |
| `local_only` | Local development settings such as `.env.local`. Keep these files out of Git |

Configure production values in the deployment environment and test build-time and runtime settings separately. Fail clearly if privileged server configuration is missing. Administrator initialization is project-specific. Use an explicit authenticated entry point with retry-safe behavior and an audit trail after production resources are ready.

## Production deployment

1. Freeze the intended commit or build. Confirm release authorization and verify the production database, auth, storage, and environment variables.
2. Apply and record production migrations. Keep development business-data sync disabled unless the release plan separately authorizes it.
3. Deploy the intended revision. Test health, auth, data reads and writes, storage upload and deletion, AI routes, runtime settings, and permission boundaries. Check browser policies for embedded apps.
4. Run first-admin initialization where the project requires it. Restrict the entry point or rotate temporary credentials when the project design permits.
5. Record verification evidence, remaining issues, and rollback steps in the production handoff.

## Single HTML and embedding

A static frontend that can run independently may support an inline bundle. Applications with auth, database, or API routes need a hosted backend. An HTML wrapper can load the deployed URL in an iframe. Record whether the deliverable is self-contained, depends on the network, or needs iframe permissions. Check HTTPS, Content Security Policy, `X-Frame-Options`, cookies, and mobile interaction.

See the [mode selection guide](docs/single-html-mode-selection.md), [template catalog](templates/single-html/catalog.md), and [packaging example](examples/single-html-embed-workflow.md) for `scripts/single_html_tool.py`. The [interactive teaching example](examples/interactive-teaching-html.md) covers a static prototype, interaction, assets, and optional AI explanations. The [sample validation record](examples/single-html-demo/VALIDATION.md) shows local checks for an iframe wrapper and identifies browser checks still needed.

## Audit tools

Run these examples from the skill checkout and replace the audit target `.` with the project path. From an application directory, use absolute script paths to the installed skill.

```bash
python scripts/coze_project_audit.py . --format md --strict
python scripts/coze_env_audit.py . --format md --strict
python scripts/check_supabase_consistency.py
python scripts/validate_skill_package.py .
```

The first two commands check projects and environment boundaries, including private env files, client-exposed credentials, default administrators, silent credential fallback, cross-environment data sync, temporary URLs, and migration practices. The Supabase check compares local and deployed settings. It can contact the deployed site when a URL is supplied or discovered in the environment. The last command validates the skill package structure and references.

## Documentation and provenance

- [Environment separation](docs/environment-separation.md), [environment variables](docs/environment-variables.md), and [database and storage lifecycle](docs/database-storage-lifecycle.md).
- [Production deployment](docs/production-deployment.md), [first-admin initialization](docs/auth-bootstrap-patterns.md), and the [Relay Studio case study](examples/relay-studio-dev-prod-hardening.md).
- The Coze development and production reference is available as [Markdown](reference/Coze开发与生产环境技术参考-v2.0.md) and [PDF](reference/Coze开发与生产环境技术参考-v2.0.pdf). The [evidence map](docs/official-evidence-map.md) separates official platform documentation, observed behavior, and project examples.

## Templates and layout

- For planning, use the [architecture blueprint](templates/architecture-blueprint.md), [environment matrix](templates/environment-matrix.md), [build prompts](templates/coze-build-prompts.md), and [workflow contract](templates/workflow-contract.md).
- For releases, use the [production readiness checklist](templates/production-readiness-checklist.md) and [handoff template](templates/production-handoff.md). [Single-HTML templates](templates/single-html/) cover embedding layouts.
- [scripts/](scripts/) contains tooling, [evals/](evals/) contains evaluation cases, and [examples/](examples/) contains project examples. See [VERSION](VERSION) and [CHANGELOG.md](CHANGELOG.md) for releases.

## Local and published files

Keep production credentials, private environment settings, internal design drafts, development state and delivery outputs local. Public example settings use placeholders. Project-private documents can live in `docs/internal/` or `docs-private/`.

## License

[MIT](LICENSE)
