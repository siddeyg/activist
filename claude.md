# Claude Code Assistant Context for Activist.org

**Last Updated:** 2025-11-17
**Project**: activist.org
**License**: AGPL-3.0-or-later

## Quick Reference for AI Assistants

This document provides essential context for AI coding assistants (Claude, Copilot, etc.) working on the activist.org codebase.

## Project Overview

Activist.org is a **full-stack activism platform** built to empower social movements, activist organizations, and community groups. The platform enables:

- **Organizations**: Creating and managing activist organizations
- **Groups**: Sub-groups within organizations for focused campaigns
- **Events**: Organizing both online and offline activist events
- **Resources**: Sharing educational materials and toolkits
- **Discussions**: Community engagement and collaboration

**Mission**: To strengthen activism through open-source technology while protecting user privacy and security.

## Architecture at a Glance

```
Frontend (Nuxt.js/Vue 3 + TypeScript) ←→ REST API ←→ Backend (Django 5 + DRF) ←→ PostgreSQL 15
```

- **Monorepo**: `/frontend` and `/backend` in single repository
- **API Version**: v1 (all endpoints prefixed `/v1/`)
- **Auth**: JWT tokens (60min access, 24h refresh)
- **Deployment**: Netlify (frontend), FlokiNET Iceland (backend)

## Directory Structure

```
activist/
├── frontend/              # Nuxt.js application
│   └── app/
│       ├── components/    # Vue components (26 subdirectories)
│       ├── pages/         # File-based routing
│       ├── composables/   # Composition API hooks
│       ├── services/      # API service layer
│       ├── stores/        # Pinia state management
│       └── types/         # TypeScript definitions
├── backend/               # Django application
│   ├── core/             # Core settings & utilities
│   ├── authentication/   # User auth & sessions
│   ├── communities/      # Organizations & groups
│   │   ├── organizations/
│   │   └── groups/
│   ├── events/           # Event management
│   └── content/          # Shared content (images, locations, etc.)
├── docs/                 # Product documentation
├── ARCHITECTURE.md       # Comprehensive architecture docs
├── CONTRIBUTING.md       # Contribution guidelines
├── STYLEGUIDE.md        # Code style guide
└── CHANGELOG.md         # Release notes
```

## Technology Stack Quick Reference

### Frontend
- **Framework**: Nuxt.js 4.1.2 (Vue 3)
- **Language**: TypeScript 5.9.3
- **Styling**: Tailwind CSS 4.1.14
- **State**: Pinia 3.0.3
- **Testing**: Vitest 3.2.4, Playwright 1.55.1
- **Package Manager**: Yarn 4.10.3

### Backend
- **Framework**: Django 5.2.8
- **API**: Django REST Framework 3.16.1
- **Database**: PostgreSQL 15
- **Auth**: djangorestframework-simplejwt 5.5.1
- **Testing**: pytest with 90% coverage requirement
- **Linting**: Ruff 0.14.5, mypy

## Code Conventions

### General Rules
1. **AGPL-3.0-or-later License**: Every file must have SPDX header
2. **Type Safety**: Use TypeScript (frontend) and type hints (backend)
3. **Testing**: Write tests for all new features (90% coverage target)
4. **Documentation**: Update docs when changing APIs or architecture

### Frontend Conventions

**File Naming:**
- Components: PascalCase (e.g., `BtnAction.vue`, `ModalUploadImage.vue`)
- Composables: camelCase with `use` prefix (e.g., `useUser.ts`)
- Services: camelCase (e.g., `event.service.ts`)
- Types: camelCase (e.g., `event.ts`, `organization.ts`)

**Component Structure:**
```vue
<!-- SPDX-License-Identifier: AGPL-3.0-or-later -->
<template>
  <!-- Template -->
</template>

<script setup lang="ts">
// Imports
// Props/emits
// Composables
// Reactive state
// Functions
</script>

<style scoped>
/* Tailwind classes preferred over custom CSS */
</style>
```

**API Calls:**
- Always use service layer (never axios directly in components)
- Location: `/frontend/app/services/{domain}/{entity}.service.ts`
- Pattern:
```typescript
export async function getEntity(id: string): Promise<Entity> {
  return await httpService.get(`/entities/${id}`);
}
```

**State Management:**
- Local state: `ref()` or `reactive()` in components
- Global state: Pinia stores in `/frontend/app/stores/`
- Persistent state: Use pinia-plugin-persistedstate

**Composables:**
- Reusable logic extracted to `/frontend/app/composables/`
- Prefix with `use` (e.g., `useUser`, `useForm`)
- Return reactive refs and functions

### Backend Conventions

**File Organization:**
- Each Django app has: `models.py`, `views.py`, `serializers.py`, `urls.py`, `tests/`
- Tests in subdirectories by entity: `tests/entity/test_entity_operation.py`

**Model Naming:**
```python
class Event(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    created_by = models.ForeignKey(UserModel, on_delete=models.CASCADE)
    # ... fields
```

**View Pattern:**
```python
class EntityAPIView(GenericAPIView[Entity]):
    queryset = Entity.objects.all()
    serializer_class = EntitySerializer
    pagination_class = CustomPagination
    permission_classes = [IsAuthenticatedOrReadOnly]

    def get(self, request: Request) -> Response:
        # Implementation
```

**Serializer Pattern:**
```python
class EntitySerializer(serializers.ModelSerializer):
    # Nested serializers for related data
    related_field = RelatedSerializer(many=True, read_only=True)

    class Meta:
        model = Entity
        fields = "__all__"
```

**API Endpoints:**
- Prefix: `/v1/{app}/{entity}/`
- Example: `/v1/events/`, `/v1/communities/organizations/`
- Response format: camelCase (via djangorestframework-camel-case)

## Common Tasks

### Adding a New API Endpoint

**Backend:**
1. Add method to view class in `{app}/views.py`
2. Add route to `{app}/urls.py`
3. Add/update serializer in `{app}/serializers.py`
4. Write tests in `{app}/tests/`
5. Run: `pytest` and ensure 90% coverage

**Frontend:**
1. Add service function in `/frontend/app/services/{app}/{entity}.service.ts`
2. Create/update composable if needed
3. Use in component via composable or direct service call
4. Write tests in `/frontend/test/`

### Adding a New Model

**Backend:**
1. Define model in `{app}/models.py`
```python
class NewEntity(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    created_by = models.ForeignKey(UserModel, on_delete=models.CASCADE)
    creation_date = models.DateTimeField(auto_now_add=True)
```
2. Create migration: `python manage.py makemigrations`
3. Apply migration: `python manage.py migrate`
4. Create serializer, views, URLs
5. Add factory in `{app}/factories.py` for tests

**Frontend:**
1. Add TypeScript type in `/frontend/app/types/entities/`
```typescript
export interface NewEntity {
  id: string;
  createdBy: string;
  creationDate: string;
}
```
2. Create service functions
3. Add to relevant store if needed

### Adding a New Component

1. Create file: `/frontend/app/components/{category}/{ComponentName}.vue`
2. Follow Vue 3 Composition API pattern
3. Use TypeScript for props and emits
4. Import via auto-import (Nuxt convention)
5. Write tests: `/frontend/test/components/{category}/{ComponentName}.test.ts`

### Running Tests

**Frontend:**
```bash
cd frontend
yarn test              # Unit tests (Vitest)
yarn test:coverage     # With coverage
yarn test:e2e          # E2E tests (Playwright)
```

**Backend:**
```bash
cd backend
pytest                          # All tests
pytest --cov                    # With coverage
pytest {app}/tests/             # Specific app
pytest {app}/tests/test_file.py # Specific file
```

### Linting & Formatting

**Frontend:**
```bash
cd frontend
yarn prettier         # Format with Prettier
yarn lint            # ESLint
yarn typecheck       # TypeScript check
```

**Backend:**
```bash
cd backend
ruff format .        # Format with Ruff
ruff check .         # Lint with Ruff
mypy .              # Type check with mypy
```

**Pre-commit (both):**
```bash
pre-commit run --all-files
```

## Key Files to Know

### Configuration Files

| File | Purpose |
|------|---------|
| `frontend/nuxt.config.ts` | Nuxt configuration, modules, auth setup |
| `frontend/tailwind.config.ts` | Tailwind CSS customization |
| `backend/core/settings.py` | Django settings, database, middleware |
| `backend/core/urls.py` | Root URL configuration, API schema |
| `docker-compose.yml` | Local development environment |
| `.env.dev` | Development environment variables |
| `.pre-commit-config.yaml` | Pre-commit hooks configuration |

### Important Implementation Files

| File | Lines | Purpose |
|------|-------|---------|
| `backend/events/views.py` | 745 | Event API endpoints, calendar export |
| `backend/events/serializers.py` | 430 | Event serialization with nested data |
| `backend/events/models.py` | 263 | Event model with M2M relationships |
| `backend/core/settings.py` | 319 | Django configuration |
| `frontend/app/pages/events/create.vue` | ~400 | Multi-step event creation form |

## Known Issues & TODOs

### High Priority
1. **Modal Upload Duplication** (`ModalUploadImageOrganization.vue` & `ModalUploadImageGroup.vue`)
   - Issue: Nearly identical code in two components
   - Solution: Extract to `useImageUpload` composable
   - Files: `/frontend/app/components/modal/upload-image/Modal*.vue`

2. **Event Form Validation** (`/frontend/app/pages/events/create.vue:362,369`)
   - Issue: Validation checks needed before page navigation
   - Solution: Add validation in `handleNext()` function

3. **Captcha Integration** (`/frontend/app/pages/auth/sign-in.vue:101`)
   - Issue: Placeholder for captcha check
   - Solution: Integrate actual captcha service

### Medium Priority
4. **Missing Toast Notifications**
   - `/frontend/app/pages/groups/create.vue:145`
   - `/frontend/app/pages/resources/create.vue:146`
   - Solution: Add toast notification on success

5. **Topic Selection Refactoring** (`CardTopicSelection.vue:106`)
   - Issue: Component too complex
   - Solution: Extract logic to composables

6. **Cluster Map Readability** (`useClusterMap.ts:116`)
   - Issue: Complex function needs refactoring
   - Solution: Break into smaller functions

### Low Priority
7. **User Permission Logic** (`useUser.ts:10`)
   - Note: Can be expanded for complex permissions
   - Future consideration

8. **Event Type Field** (`types/events/event.ts:25`)
   - TODO: Convert to array
   - Future API change

## Testing Guidelines

### Frontend Testing

**Unit Tests (Vitest):**
- Test composables in isolation
- Test component logic
- Mock API calls using services
- Location: `/frontend/test/`

**E2E Tests (Playwright):**
- Test user workflows (sign up, create event, etc.)
- Test accessibility (axe-core integration)
- Page object pattern
- Location: `/frontend/test-e2e/`

### Backend Testing

**Pattern:**
- One test file per operation per entity
- Use factory-boy for test data
- Test success and failure cases
- Test permissions

**Example:**
```python
def test_event_create_authenticated(api_client, user):
    """Test authenticated user can create event."""
    api_client.force_authenticate(user=user)
    data = EventFactory.build()
    response = api_client.post("/v1/events/", data)
    assert response.status_code == 201
```

## Security Considerations

1. **Authentication**: All state-changing operations require JWT auth
2. **Authorization**: Use custom permission classes (`IsAdminStaffCreatorOrReadOnly`)
3. **Input Validation**: Serializer validation + model validation
4. **SQL Injection**: Always use Django ORM (parameterized queries)
5. **XSS**: Vue auto-escapes, TipTap sanitizes rich text
6. **File Uploads**: Pillow validation, UUID naming, size limits
7. **Rate Limiting**: 150/min anon, 200/min auth

## API Response Patterns

### Success Response (GET single)
```json
{
  "id": "uuid",
  "name": "Event Name",
  "createdBy": {
    "id": "uuid",
    "username": "user123"
  },
  "faqs": [...]
}
```

### Success Response (GET list)
```json
{
  "count": 100,
  "next": "url",
  "previous": "url",
  "results": [...]
}
```

### Error Response
```json
{
  "detail": "Error message"
}
```

### Validation Error
```json
{
  "field_name": ["Error message 1", "Error message 2"]
}
```

## Performance Best Practices

### Frontend
- Use `computed()` for derived state
- Lazy load components with `defineAsyncComponent()`
- Debounce search inputs
- Virtual scrolling for long lists (consider)

### Backend
- Use `select_related()` for foreign keys
- Use `prefetch_related()` for many-to-many
- Add `order_by()` to all querysets
- Use pagination for all list endpoints

## Internationalization (i18n)

**Frontend:**
- Translation keys: `i18n.{section}.{subsection}.{key}`
- Example: `$t("i18n.components.btn.submit")`
- Files: `/frontend/i18n/locales/{lang}.json`

**Integration:**
- Weblate for community translations
- 10+ supported languages

## Useful Commands

### Development
```bash
# Frontend
cd frontend && yarn dev              # Dev server
cd frontend && yarn build            # Production build

# Backend
cd backend && python manage.py runserver  # Dev server
cd backend && python manage.py shell      # Django shell
cd backend && python manage.py migrate    # Run migrations

# Docker (easiest)
docker-compose up                    # Start all services
docker-compose down                  # Stop all services
```

### Database
```bash
# Create migrations
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Populate dev data
python manage.py populate_db

# Wait for database
python manage.py wait_for_db
```

### Testing
```bash
# All tests
yarn test && cd ../backend && pytest

# Coverage
yarn test:coverage && cd ../backend && pytest --cov
```

## Debugging Tips

### Frontend
- Use Vue DevTools (browser extension)
- Use Pinia DevTools for state inspection
- Check Network tab for API calls
- Use `console.log()` sparingly (prefer debugger)

### Backend
- Use Django Debug Toolbar (if installed)
- Check logs: `logger.info()`, `logger.exception()`
- Use `pdb` for breakpoints: `import pdb; pdb.set_trace()`
- Django shell for testing queries: `python manage.py shell`

### Common Issues
1. **CORS errors**: Check `CORS_ALLOWED_ORIGINS` in settings.py
2. **Auth errors**: Check token expiration, refresh if needed
3. **404 errors**: Verify URL patterns in urls.py
4. **Type errors**: Run `yarn typecheck` or `mypy`
5. **Migration conflicts**: Reset and recreate migrations

## Resources

### Documentation
- Main README: `/README.md`
- Contributing Guide: `/CONTRIBUTING.md`
- Style Guide: `/STYLEGUIDE.md`
- Architecture: `/ARCHITECTURE.md`
- Frontend Testing: `/FRONTEND_TESTING.md`
- Backend Testing: `/BACKEND_TESTING.md`

### External Docs
- Nuxt: https://nuxt.com/docs
- Vue 3: https://vuejs.org/guide
- Django: https://docs.djangoproject.com/en/5.2/
- DRF: https://www.django-rest-framework.org/
- Tailwind: https://tailwindcss.com/docs
- Pinia: https://pinia.vuejs.org/

### Project Links
- Website: https://activist.org
- GitHub: https://github.com/activist-org/activist
- Issue Tracker: https://github.com/activist-org/activist/issues
- Weblate: https://hosted.weblate.org/projects/activist/

## Contact & Community

- **Matrix**: Open source coordination (link in README)
- **GitHub Issues**: Bug reports, feature requests
- **GitHub Discussions**: Q&A, ideas

## Version History

- **v1.0** (2025-11-17): Initial comprehensive documentation

---

**For AI Assistants**: When modifying code:
1. Follow the style guide strictly
2. Add tests for new features
3. Update relevant documentation
4. Check for similar code (avoid duplication)
5. Consider security implications
6. Verify type safety
7. Run linters before suggesting changes

**Common AI Assistant Workflows**:
- "Add a new API endpoint for X" → Follow backend endpoint pattern
- "Create a new component for Y" → Follow Vue component pattern
- "Fix bug in Z" → Read tests, understand expected behavior, fix, add test
- "Refactor X" → Ensure tests pass before and after
- "Add feature X" → Design, implement, test, document

Remember: Activist.org prioritizes **user privacy**, **security**, and **accessibility**. Always consider these in your implementations.
