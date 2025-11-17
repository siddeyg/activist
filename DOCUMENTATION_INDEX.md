# Activist.org - Documentation Index

**Last Updated:** 2025-11-17
**Version:** 1.0

## Overview

This index provides a comprehensive guide to all documentation available for the activist.org project. Documentation is organized by audience and purpose to help you find the information you need quickly.

## Quick Start

| I want to... | Read this |
|--------------|-----------|
| Understand the project | [README.md](#project-overview) |
| Start contributing | [CONTRIBUTING.md](#contributing) |
| Set up my dev environment | [CONTRIBUTING.md](#contributing) → Setup Section |
| Understand the architecture | [ARCHITECTURE.md](#architecture--technical-docs) |
| Work with AI assistants | [claude.md](#ai-assistant-context) |
| Write code | [STYLEGUIDE.md](#code-style) |
| Run tests | [Testing Documentation](#testing) |
| Deploy the application | [Deployment Docs](#deployment) (Coming soon) |

## Documentation by Audience

### For New Contributors

Start here if you're new to the project:

1. **[README.md](#project-overview)** - Project overview, features, quick start
2. **[CONTRIBUTING.md](#contributing)** - How to contribute, learning resources
3. **[STYLEGUIDE.md](#code-style)** - Coding standards and conventions
4. **[FRONTEND_TESTING.md](#testing)** - Frontend testing guidelines
5. **[BACKEND_TESTING.md](#testing)** - Backend testing guidelines

### For Developers

Reference documentation for active development:

1. **[ARCHITECTURE.md](#architecture--technical-docs)** - Comprehensive architecture guide
2. **[claude.md](#ai-assistant-context)** - AI assistant context and patterns
3. **[CODEBASE_ANALYSIS.md](#codebase-analysis)** - Deep code analysis and recommendations
4. **[STYLEGUIDE.md](#code-style)** - Code style and conventions

### For Maintainers

Documentation for project maintenance:

1. **[CODEBASE_ANALYSIS.md](#codebase-analysis)** - Code quality assessment
2. **[CHANGELOG.md](#project-overview)** - Release notes and history
3. **[SECURITY.md](#security)** - Security policy and vulnerability reporting
4. **[LOCALIZATION.md](#localization)** - Translation and i18n management

### For Users

End-user documentation:

1. **[docs/](./docs/)** - Product documentation and user guides
2. **[Website](https://activist.org)** - Official website with tutorials

### For AI Assistants

Specialized documentation for AI coding assistants:

1. **[claude.md](#ai-assistant-context)** - Claude Code context
2. **[ARCHITECTURE.md](#architecture--technical-docs)** - Technical architecture
3. **[STYLEGUIDE.md](#code-style)** - Code conventions

## Complete Documentation List

### Project Overview

#### README.md
- **Purpose**: Project introduction, features, quick start
- **Audience**: Everyone
- **Contents**:
  - Project description and mission
  - Key features
  - Technology stack overview
  - Quick start guide
  - Community links
  - License information
- **Link**: [README.md](./README.md)

#### CHANGELOG.md
- **Purpose**: Track version history and changes
- **Audience**: Maintainers, contributors, users
- **Contents**:
  - Release notes
  - Breaking changes
  - New features
  - Bug fixes
  - Semantic versioning
- **Link**: [CHANGELOG.md](./CHANGELOG.md)

### Contributing

#### CONTRIBUTING.md
- **Purpose**: Comprehensive contribution guide
- **Audience**: New and existing contributors
- **Size**: 36KB+
- **Contents**:
  - Code of conduct
  - Learning resources (Python, Django, Vue, TypeScript)
  - Development environment setup
  - Docker setup
  - Development workflow
  - Git workflow and branching
  - Pull request process
  - Issue reporting
  - Feature requests
- **Link**: [CONTRIBUTING.md](./CONTRIBUTING.md)

### Code Style

#### STYLEGUIDE.md
- **Purpose**: Code style guidelines and conventions
- **Audience**: All contributors
- **Size**: 22KB
- **Contents**:
  - Python style guide (PEP 8, Django conventions)
  - TypeScript/JavaScript style guide
  - Vue component conventions
  - Naming conventions
  - Documentation standards
  - Testing standards
  - Git commit message format
- **Link**: [STYLEGUIDE.md](./STYLEGUIDE.md)

### Architecture & Technical Docs

#### ARCHITECTURE.md
- **Purpose**: Comprehensive technical architecture documentation
- **Audience**: Developers, architects, technical contributors
- **Size**: 30KB+
- **Contents**:
  - System architecture overview
  - Technology stack details
  - Frontend architecture (Nuxt/Vue)
  - Backend architecture (Django/DRF)
  - Database schema and relationships
  - API design and patterns
  - Security architecture
  - Deployment architecture
  - Performance considerations
  - Scalability roadmap
- **Link**: [ARCHITECTURE.md](./ARCHITECTURE.md)

#### CODEBASE_ANALYSIS.md
- **Purpose**: Deep analysis of codebase health and quality
- **Audience**: Maintainers, senior developers
- **Size**: 28KB+
- **Contents**:
  - Project metrics and statistics
  - Architecture analysis
  - Code quality assessment (4.2/5)
  - Identified issues (categorized by priority)
  - Security analysis (4.4/5)
  - Performance analysis (3.8/5)
  - Testing coverage (4.7/5)
  - Dependencies analysis
  - Detailed recommendations
  - Action items with timelines
- **Link**: [CODEBASE_ANALYSIS.md](./CODEBASE_ANALYSIS.md)

#### DOCUMENTATION_INDEX.md (This File)
- **Purpose**: Central index for all documentation
- **Audience**: Everyone
- **Contents**:
  - Documentation organized by audience
  - Quick reference links
  - Descriptions of each document
- **Link**: [DOCUMENTATION_INDEX.md](./DOCUMENTATION_INDEX.md)

### AI Assistant Context

#### claude.md
- **Purpose**: Context and guidelines for AI coding assistants
- **Audience**: AI assistants (Claude, Copilot, etc.), developers using AI tools
- **Size**: 20KB+
- **Contents**:
  - Project overview for AI
  - Quick reference (stack, structure)
  - Code conventions and patterns
  - Common tasks and workflows
  - API patterns and examples
  - Testing guidelines
  - Known issues and TODOs
  - Debugging tips
  - Security considerations
  - Resource links
- **Link**: [claude.md](./claude.md)

### Testing

#### FRONTEND_TESTING.md
- **Purpose**: Frontend testing guidelines and best practices
- **Audience**: Frontend developers
- **Contents**:
  - Vitest unit testing guide
  - Playwright E2E testing guide
  - Testing patterns and examples
  - Accessibility testing
  - Test organization
  - Mocking strategies
- **Link**: [FRONTEND_TESTING.md](./FRONTEND_TESTING.md)

#### BACKEND_TESTING.md
- **Purpose**: Backend testing guidelines and best practices
- **Audience**: Backend developers
- **Contents**:
  - pytest testing guide
  - Factory pattern usage
  - API testing patterns
  - Test organization standards
  - Coverage requirements (90%)
  - Testing database interactions
- **Link**: [BACKEND_TESTING.md](./BACKEND_TESTING.md)

### Security

#### SECURITY.md
- **Purpose**: Security policy and vulnerability reporting
- **Audience**: Security researchers, contributors, users
- **Contents**:
  - Supported versions
  - Vulnerability reporting process
  - Security best practices
  - Responsible disclosure policy
- **Link**: [SECURITY.md](./SECURITY.md)

### Localization

#### LOCALIZATION.md
- **Purpose**: Translation and internationalization guide
- **Audience**: Translators, i18n contributors
- **Contents**:
  - Weblate integration guide
  - Translation workflow
  - Adding new languages
  - Translation keys structure
  - Testing translations
- **Link**: [LOCALIZATION.md](./LOCALIZATION.md)

### Backend-Specific

#### backend/REDIS_IMPLEMENTATION.md
- **Purpose**: Redis integration plans and notes
- **Audience**: Backend developers, DevOps
- **Contents**:
  - Redis use cases (caching, sessions, rate limiting)
  - Implementation roadmap
  - Configuration notes
- **Link**: [backend/REDIS_IMPLEMENTATION.md](./backend/REDIS_IMPLEMENTATION.md)

### Product Documentation

#### docs/
- **Purpose**: End-user documentation and guides
- **Audience**: Platform users, activists, organizations
- **Contents**:
  - User guides
  - Feature documentation
  - Use cases
  - FAQ
  - Community guidelines
  - Legal documentation (trademark, privacy)
- **Link**: [docs/](./docs/)
- **Note**: Rendered on documentation site

## Configuration Documentation

### Frontend Configuration

| File | Purpose |
|------|---------|
| `frontend/nuxt.config.ts` | Nuxt configuration, modules, auth, security |
| `frontend/tailwind.config.ts` | Tailwind CSS customization |
| `frontend/tsconfig.json` | TypeScript compiler configuration |
| `frontend/vitest.config.mts` | Vitest unit test configuration |
| `frontend/playwright.config.mts` | Playwright E2E test configuration |
| `frontend/package.json` | Dependencies, scripts, project metadata |

### Backend Configuration

| File | Purpose |
|------|---------|
| `backend/core/settings.py` | Django settings, database, middleware, security |
| `backend/core/urls.py` | URL routing, API schema endpoints |
| `backend/pyproject.toml` | Ruff, pytest, mypy, coverage configuration |
| `backend/requirements.txt` | Production dependencies |
| `backend/requirements-dev.txt` | Development dependencies |

### Shared Configuration

| File | Purpose |
|------|---------|
| `.env.dev` | Development environment variables |
| `docker-compose.yml` | Docker services configuration |
| `.pre-commit-config.yaml` | Pre-commit hooks (6 sets) |
| `.gitignore` | Git ignore patterns |
| `.editorconfig` | Editor settings |
| `.prettierrc` | Prettier code formatting |

## CI/CD Documentation

### GitHub Actions Workflows

All workflows located in `.github/workflows/`:

| Workflow | Triggers | Purpose |
|----------|----------|---------|
| `pr_ci_backend.yaml` | Pull Request | Backend linting, type checking, tests |
| `pr_ci_frontend.yaml` | Pull Request | Frontend linting, type checking, tests |
| `pr_ci_playwright_e2e.yaml` | Manual | E2E integration tests |
| `pr_ci_i18n.yaml` | Pull Request | Translation completeness checks |
| `pr_ci_ts_backend_check.yaml` | Pull Request | TypeScript validation for backend |
| `pr_ci_license_header_check.yaml` | Pull Request | SPDX license header validation |
| `pr_ci_maintainer_checklist.yaml` | Pull Request | Maintainer review checklist |
| `check_dependency_updates.yaml` | Schedule | Dependency version checking |
| `owasp_zap_full_scan.yaml` | Manual | Security vulnerability scanning |

## External Resources

### Official Links

- **Website**: https://activist.org
- **GitHub Repository**: https://github.com/activist-org/activist
- **Issue Tracker**: https://github.com/activist-org/activist/issues
- **Weblate (Translations)**: https://hosted.weblate.org/projects/activist/

### Technology Documentation

#### Frontend
- [Nuxt.js Documentation](https://nuxt.com/docs)
- [Vue 3 Guide](https://vuejs.org/guide)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Pinia Documentation](https://pinia.vuejs.org/)
- [Vitest Guide](https://vitest.dev/guide/)
- [Playwright Docs](https://playwright.dev/docs/intro)

#### Backend
- [Django Documentation](https://docs.djangoproject.com/en/5.2/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [PostgreSQL Manual](https://www.postgresql.org/docs/15/index.html)
- [pytest Documentation](https://docs.pytest.org/)

### Learning Resources

See [CONTRIBUTING.md](./CONTRIBUTING.md) for comprehensive learning resources including:
- Python and Django tutorials
- Vue and TypeScript courses
- Testing guides
- Git and GitHub workflows

## Documentation Standards

### Creating New Documentation

When creating new documentation, follow these guidelines:

1. **File Naming**:
   - Use SCREAMING_SNAKE_CASE for root-level docs (e.g., `SECURITY.md`)
   - Use lowercase for directories (e.g., `docs/`)
   - Use descriptive names

2. **SPDX Headers**:
   - All code files must have AGPL-3.0-or-later header
   - Documentation files should include license notice

3. **Structure**:
   - Start with title (H1)
   - Add metadata (date, version, purpose)
   - Include table of contents for long docs (>1000 words)
   - Use headers hierarchically (H1 → H2 → H3)
   - Add "Last Updated" date

4. **Content**:
   - Write for your audience
   - Use examples and code snippets
   - Link to related documentation
   - Keep information current

5. **Maintenance**:
   - Review quarterly
   - Update when code changes affect docs
   - Archive outdated documentation

### Documentation Checklist

New documentation should include:

- [ ] Title and purpose statement
- [ ] Target audience
- [ ] Last updated date
- [ ] Table of contents (if >1000 words)
- [ ] Clear, concise content
- [ ] Code examples (where applicable)
- [ ] Links to related docs
- [ ] Links to external resources
- [ ] Contact information (if needed)

## Getting Help

### For Contributors

- **Questions**: Open a GitHub Discussion
- **Bugs**: Report via GitHub Issues using bug report template
- **Features**: Request via GitHub Issues using feature request template
- **Chat**: Join Matrix community (link in README)

### For Users

- **Help**: Visit [docs/](./docs/) for user guides
- **Contact**: Use contact page on activist.org
- **Community**: Join community channels (links in README)

## Contributing to Documentation

Documentation improvements are always welcome!

1. **Small Fixes**: Fix typos, broken links, clarifications
   - Make changes directly in GitHub or locally
   - Submit pull request

2. **Large Changes**: New sections, restructuring
   - Open an issue first to discuss
   - Get maintainer approval
   - Submit pull request

3. **New Documentation**: Adding entirely new docs
   - Discuss need with maintainers
   - Follow documentation standards
   - Update this index
   - Submit pull request

### Documentation Style Guide

- Use clear, simple language
- Write in present tense
- Use active voice
- Break up long paragraphs
- Use bullet points for lists
- Include code examples
- Link to related content
- Test all code examples

## Roadmap

### Upcoming Documentation

Planned documentation additions:

- **API_REFERENCE.md** - Comprehensive API documentation
- **DEPLOYMENT.md** - Production deployment guide
- **MONITORING.md** - Monitoring and observability guide
- **PERFORMANCE.md** - Performance optimization guide
- **TROUBLESHOOTING.md** - Common issues and solutions

### Documentation Improvements

- Add more code examples
- Create video tutorials
- Interactive API documentation
- Localized documentation (non-English)
- Searchable documentation site

## Maintenance Schedule

- **Weekly**: Fix reported issues, update outdated links
- **Monthly**: Review recent code changes, update relevant docs
- **Quarterly**: Comprehensive review of all documentation
- **Annually**: Major documentation overhaul if needed

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-11-17 | Initial comprehensive documentation index |

---

**Maintainers**: Activist.org Documentation Team
**Contact**: Via GitHub Issues or Discussions
**License**: AGPL-3.0-or-later

**Need help finding documentation?** Open an issue with the "documentation" label!
