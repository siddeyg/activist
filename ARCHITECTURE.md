# Activist.org - Architecture Documentation

**Version:** 1.0
**Last Updated:** 2025-11-17
**License:** AGPL-3.0-or-later

## Table of Contents

1. [Overview](#overview)
2. [System Architecture](#system-architecture)
3. [Technology Stack](#technology-stack)
4. [Frontend Architecture](#frontend-architecture)
5. [Backend Architecture](#backend-architecture)
6. [Database Schema](#database-schema)
7. [API Design](#api-design)
8. [Security Architecture](#security-architecture)
9. [Deployment Architecture](#deployment-architecture)
10. [Performance Considerations](#performance-considerations)

## Overview

Activist.org is a modern, full-stack web application designed to empower activists and social organizations. The platform follows a monorepo structure with clear separation between frontend and backend concerns, implementing a RESTful API architecture with JWT-based authentication.

### Key Characteristics

- **Monorepo Structure**: Single repository containing both frontend and backend
- **API-First Design**: Backend provides a comprehensive REST API (v1)
- **Microservices-Ready**: Modular architecture allows for future service extraction
- **Type-Safe**: TypeScript on frontend, Python type hints with mypy on backend
- **Test-Driven**: 90% minimum test coverage requirement
- **Internationalized**: Built-in support for 10+ languages via Weblate

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   Client Browser                        │
│              (Vue 3 SPA - Static Assets)                │
└────────────────────┬────────────────────────────────────┘
                     │ HTTPS/REST API
                     │ JSON payloads (camelCase)
                     │ JWT Token Authentication
                     ▼
┌─────────────────────────────────────────────────────────┐
│              API Gateway / Load Balancer                │
│            (Rate Limiting: 150-200 req/min)             │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│          Django REST Framework Backend                  │
│                                                          │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │  Auth API   │  │Communities API│  │  Events API   │  │
│  │   (v1)      │  │    (v1)       │  │    (v1)       │  │
│  └─────────────┘  └──────────────┘  └───────────────┘  │
│                                                          │
│  ┌─────────────────────────────────────────────────┐    │
│  │         Core Services & Middleware              │    │
│  │  - Authentication (JWT)                         │    │
│  │  - Permission System                            │    │
│  │  - Exception Handling                           │    │
│  │  - Pagination & Filtering                       │    │
│  └─────────────────────────────────────────────────┘    │
└────────────────────┬────────────────────────────────────┘
                     │ ORM (Django Models)
                     ▼
┌─────────────────────────────────────────────────────────┐
│            PostgreSQL Database (15.0)                   │
│                                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │  Users   │  │   Orgs   │  │  Events  │  │Content │ │
│  └──────────┘  └──────────┘  └──────────┘  └────────┘ │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│              Media Storage (File System)                │
│         User-uploaded images & documents                │
└─────────────────────────────────────────────────────────┘
```

### Component Interaction Flow

**User Authentication Flow:**
```
User → Frontend (Login Form)
     → Backend (/v1/auth/sign_in)
     → Database (User Validation)
     → Backend (Generate JWT Access & Refresh Tokens)
     → Frontend (Store tokens in localStorage)
     → Frontend (Set Authorization header for subsequent requests)
```

**Event Creation Flow:**
```
User → Frontend (Event Form)
     → Frontend (Client-side Validation)
     → Backend (/v1/events/ POST)
     → Backend (Create Location if offline)
     → Backend (Create Event with relations)
     → Database (Transaction)
     → Backend (Return Event with nested data)
     → Frontend (Update Pinia store)
     → Frontend (Redirect to event page)
```

## Technology Stack

### Frontend Stack

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| **Framework** | Nuxt.js | 4.1.2 | Vue 3 meta-framework with SSG |
| **Language** | TypeScript | 5.9.3 | Type-safe JavaScript |
| **Styling** | Tailwind CSS | 4.1.14 | Utility-first CSS framework |
| **UI Components** | Headless UI | 1.7.23 | Unstyled, accessible components |
| **State Management** | Pinia | 3.0.3 | Vue state management |
| **HTTP Client** | Axios | 1.12.2 | Promise-based HTTP client |
| **Authentication** | Nuxt Auth | 1.1.0 | Authentication module |
| **Rich Text** | TipTap | 3.8.0 | Prosemirror-based editor |
| **Maps** | MapLibre GL | 5.8.0 | Open-source mapping |
| **Form Validation** | Zod + VeeValidate | 3.25.76 + 4.15.1 | Schema validation |
| **i18n** | Nuxt I18n | 10.1.0 | Internationalization |
| **Testing** | Vitest + Playwright | 3.2.4 + 1.55.1 | Unit & E2E tests |

### Backend Stack

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| **Framework** | Django | 5.2.8 | Python web framework |
| **API** | Django REST Framework | 3.16.1 | RESTful API toolkit |
| **Database** | PostgreSQL | 15 | Relational database |
| **Auth** | Simple JWT | 5.5.1 | JWT token authentication |
| **API Docs** | drf-spectacular | 0.29.0 | OpenAPI/Swagger docs |
| **Linting** | Ruff | 0.14.5 | Fast Python linter |
| **Type Checking** | mypy | Latest | Static type checker |
| **Testing** | pytest | Latest | Testing framework |
| **Test Data** | factory-boy | 3.3.3 | Model factories |
| **CORS** | django-cors-headers | 4.9.0 | Cross-origin requests |
| **Filtering** | django-filter | 25.2 | QuerySet filtering |
| **Server** | Gunicorn | 23.0.0 | WSGI HTTP server |

### DevOps & Tools

- **Containerization**: Docker & Docker Compose
- **CI/CD**: GitHub Actions (9 workflows)
- **Code Quality**: Pre-commit hooks (6 sets)
- **Localization**: Weblate
- **Deployment**: Netlify (frontend), FlokiNET Iceland (hosting)
- **Analytics**: Plausible (privacy-focused)
- **Security**: OWASP ZAP scanning

## Frontend Architecture

### Directory Structure

```
frontend/
├── app/
│   ├── components/          # Vue components (26 subdirectories)
│   │   ├── btn/            # Button components
│   │   ├── card/           # Card components
│   │   ├── modal/          # Modal dialogs
│   │   ├── sidebar/        # Sidebar components
│   │   ├── form/           # Form components
│   │   └── ...
│   ├── pages/              # File-based routing
│   │   ├── auth/           # Authentication pages
│   │   ├── events/         # Event pages
│   │   ├── organizations/  # Organization pages
│   │   ├── groups/         # Group pages
│   │   └── index.vue       # Landing page
│   ├── composables/        # Vue 3 composition API hooks
│   │   ├── queries/        # Data fetching (useGet*)
│   │   ├── mutations/      # Data mutations (use*Mutations)
│   │   └── use*.ts         # Utility composables
│   ├── services/           # API service layer
│   │   ├── authentication/ # Auth services
│   │   ├── communities/    # Org/Group services
│   │   ├── events/         # Event services
│   │   └── content/        # Content services
│   ├── stores/             # Pinia stores
│   │   ├── organization.ts
│   │   ├── event.ts
│   │   ├── group.ts
│   │   ├── topics.ts
│   │   └── modals.ts
│   ├── types/              # TypeScript type definitions
│   │   ├── entities/       # Domain entities
│   │   ├── content/        # Content types
│   │   └── *.ts
│   ├── middleware/         # Route middleware
│   ├── plugins/            # Nuxt plugins
│   ├── directives/         # Custom Vue directives
│   ├── layouts/            # Page layouts
│   └── assets/             # CSS and static assets
├── test/                   # Unit tests (107 files)
├── test-e2e/               # E2E tests (Playwright)
└── public/                 # Public static assets
```

### Key Architectural Patterns

#### 1. Service Layer Pattern

All API calls are abstracted into service functions:

```typescript
// frontend/app/services/events/event.service.ts
export async function getEvent(id: string): Promise<Event> {
  return await httpService.get(`/events/${id}`);
}

export async function createEvent(event: EventCreate): Promise<Event> {
  return await httpService.post('/events/', event);
}
```

**Benefits:**
- Single source of truth for API calls
- Easy to mock in tests
- Consistent error handling
- Type-safe API contracts

#### 2. Composables Pattern (Composition API)

Reusable logic extracted into composables:

```typescript
// frontend/app/composables/useUser.ts
export function useUser() {
  const isAuthenticated = computed(() => !!getAccessToken());
  const userId = computed(() => getUserId());

  return {
    isAuthenticated,
    userId,
  };
}
```

**Benefits:**
- Code reuse across components
- Testable business logic
- Reactive state management
- Better TypeScript inference

#### 3. Pinia Store Pattern

Centralized state management:

```typescript
// frontend/app/stores/organization.ts
export const useOrganizationStore = defineStore('organization', () => {
  const organizations = ref<Organization[]>([]);

  async function fetchOrganization(id: string) {
    // Fetch and update state
  }

  return {
    organizations,
    fetchOrganization,
  };
});
```

**Benefits:**
- Global state management
- Persistence with pinia-plugin-persistedstate
- DevTools integration
- Type-safe stores

#### 4. Component Organization

Components follow atomic design principles:

- **Atoms**: Buttons, inputs, icons
- **Molecules**: Cards, form fields
- **Organisms**: Sidebars, modals, complex forms
- **Pages**: Full page components

### Routing Strategy

File-based routing with Nuxt:

- `/pages/events/index.vue` → `/events`
- `/pages/events/[id].vue` → `/events/:id`
- `/pages/organizations/[id]/index.vue` → `/organizations/:id`

**Middleware Protection:**
```typescript
// frontend/app/middleware/auth.ts
definePageMeta({
  middleware: 'auth'
});
```

### State Management Strategy

**Local State:**
- Component-specific with `ref()` and `reactive()`
- Form state with VeeValidate

**Global State (Pinia):**
- User authentication status
- Current organization/event/group
- Modal visibility
- Sidebar state
- Topics and filters

**Persistent State:**
- Authentication tokens (localStorage)
- User preferences (Pinia persistence)
- Language selection (i18n)

## Backend Architecture

### Directory Structure

```
backend/
├── core/                    # Core Django configuration
│   ├── settings.py         # Django settings
│   ├── urls.py             # Root URL configuration
│   ├── permissions.py      # Custom permission classes
│   ├── exception_handler.py # Centralized error handling
│   ├── paginator.py        # Custom pagination
│   └── management/
│       └── commands/       # Django management commands
├── authentication/         # User authentication
│   ├── models.py           # User, Session models
│   ├── views.py            # Auth endpoints
│   ├── serializers.py      # Auth serializers
│   ├── urls.py             # Auth routes
│   └── tests/              # Auth tests
├── communities/            # Organizations & Groups
│   ├── organizations/
│   │   ├── models.py       # Organization models
│   │   ├── views.py        # Org API views
│   │   ├── serializers.py  # Org serializers
│   │   ├── urls.py         # Org routes
│   │   ├── factories.py    # Test factories
│   │   └── tests/          # Org tests
│   └── groups/
│       ├── models.py       # Group models
│       ├── views.py        # Group API views
│       ├── serializers.py  # Group serializers
│       └── tests/          # Group tests
├── events/                 # Event management
│   ├── models.py           # Event models
│   ├── views.py            # Event API views (745 lines)
│   ├── serializers.py      # Event serializers (430 lines)
│   ├── filters.py          # Event filtering
│   ├── urls.py             # Event routes
│   └── tests/              # Event tests
├── content/                # Shared content models
│   ├── models.py           # Image, Location, FAQ, etc.
│   ├── serializers.py      # Content serializers
│   └── tests/              # Content tests
├── fixtures/               # Seed data (JSON)
├── media/                  # User uploads
├── static/                 # Static files
└── tests/                  # Core tests
```

### Django Apps Architecture

The backend follows Django's app-based architecture with clear bounded contexts:

#### Authentication App
**Responsibilities:**
- User registration and login
- JWT token management
- Email verification
- Password reset
- Session tracking
- User flags (moderation)

**Key Models:**
- `UserModel`: Extends AbstractUser with UUID, verification, privacy settings
- `SessionModel`: Tracks active user sessions
- `Support`: User-to-user support relationships

#### Communities App
**Responsibilities:**
- Organization CRUD
- Group CRUD
- Membership management
- Organization applications with voting
- Content moderation (flags)
- FAQs, resources, images

**Key Models:**
- `Organization`: Main entity for activist organizations
- `Group`: Sub-groups within organizations
- `OrganizationMember`, `GroupMember`: Membership relations
- `OrganizationApplication`: Application workflow
- `OrganizationFlag`, `GroupFlag`: Content moderation

#### Events App
**Responsibilities:**
- Event CRUD
- Event filtering
- Calendar export (iCal format)
- Event moderation
- Event content (FAQs, resources, social links)

**Key Models:**
- `Event`: Main event entity with online/offline settings
- `EventFlag`: Content moderation
- `EventFaq`, `EventResource`, `EventSocialLink`, `EventText`: Polymorphic content

#### Content App
**Responsibilities:**
- Shared content models
- Image upload and management
- Location services
- Discussions and comments
- Tasks, tags, topics

**Key Models:**
- `Image`: File storage with UUID naming
- `Location`: Geographic data
- `Discussion`, `DiscussionEntry`: Comment threads
- `Topic`, `Tag`, `Task`: Categorization

### API ViewSet Patterns

#### Generic API Views

```python
class EventAPIView(GenericAPIView[Event]):
    queryset = Event.objects.all().order_by("id")
    serializer_class = EventSerializer
    pagination_class = CustomPagination
    filterset_class = EventFilters
    filter_backends = [DjangoFilterBackend]
    permission_classes = [IsAuthenticatedOrReadOnly]

    def get(self, request: Request) -> Response:
        # List events with filtering & pagination

    def post(self, request: Request) -> Response:
        # Create event with transaction safety
```

**Benefits:**
- Consistent pagination
- Built-in filtering
- Permission enforcement
- Type hints for better IDE support

#### Custom Permission Classes

```python
class IsAdminStaffCreatorOrReadOnly(BasePermission):
    """
    Allow read for everyone.
    Allow write for admin, staff, or creator.
    """
    def has_object_permission(self, request, view, obj):
        if request.method in SAFE_METHODS:
            return True
        return (
            request.user.is_staff or
            request.user.is_superuser or
            obj.created_by == request.user
        )
```

### Serializer Patterns

#### Nested Serialization

Events include nested related data:

```python
class EventSerializer(serializers.ModelSerializer):
    faqs = EventFaqSerializer(many=True, read_only=True)
    resources = EventResourceSerializer(many=True, read_only=True)
    discussions = DiscussionSerializer(many=True, read_only=True)
    offline_location = LocationSerializer(read_only=True)

    class Meta:
        model = Event
        fields = "__all__"
```

**Benefits:**
- Reduce API calls (fewer round-trips)
- Rich data responses
- Client-side rendering optimization

#### Separate POST Serializers

Different serializers for read and write:

```python
class EventPOSTSerializer(serializers.ModelSerializer):
    offline_location = LocationSerializer(required=False)

    class Meta:
        model = Event
        fields = ["name", "tagline", "type", "offline_location", ...]
```

**Benefits:**
- Simplified write operations
- Validation at creation time
- Prevent modification of read-only fields

### Transaction Safety

Critical operations wrapped in transactions:

```python
def post(self, request: Request) -> Response:
    serializer.is_valid(raise_exception=True)
    location = Location.objects.create(**location_data)

    try:
        serializer.save(created_by=request.user, offline_location=location)
    except ValidationError as e:
        Location.objects.filter(id=location.id).delete()
        return Response({"detail": str(e)}, status=400)
```

**Pattern:** Create dependencies first, rollback on failure.

## Database Schema

### Entity Relationship Overview

```
┌──────────────┐
│   UserModel  │
│  (UUID PK)   │
└──────┬───────┘
       │ created_by (FK)
       │
       ├──────────────────┬───────────────────┬────────────────┐
       │                  │                   │                │
       ▼                  ▼                   ▼                ▼
┌─────────────┐    ┌──────────┐       ┌──────────┐    ┌──────────┐
│Organization │    │  Group   │       │  Event   │    │Discussion│
│  (UUID PK)  │───▶│(UUID PK) │       │(UUID PK) │    │(UUID PK) │
└─────────────┘    └──────────┘       └──────────┘    └──────────┘
       │                  │                   │
       │                  │                   │
       └──────────────────┴───────────────────┘
                          │
                          ▼
                   ┌──────────────┐
                   │    Topic     │
                   │  (Many-to-   │
                   │    Many)     │
                   └──────────────┘

┌──────────────┐         ┌──────────────┐
│   Location   │◀────────│     Event    │
│  (OneToOne)  │         │ offline_loc  │
└──────────────┘         └──────────────┘

┌──────────────┐         ┌──────────────┐
│    Image     │◀────M2M─│Organization/ │
│  (UUID PK)   │         │  Group/Event │
└──────────────┘         └──────────────┘
```

### Core Models

#### UserModel
```python
id: UUID (PK)
username: CharField (unique, max 100)
email: EmailField (unique)
password: CharField (hashed)
name: CharField (max 100)
location: FK -> Location
description: TextField
verified: BooleanField
verification_code: UUIDField
icon_url: FK -> Image
is_confirmed: BooleanField
is_private: BooleanField
is_high_risk: BooleanField
creation_date: DateTimeField (auto_now_add)
```

#### Organization
```python
id: UUID (PK)
created_by: FK -> UserModel
org_name: CharField (max 255, unique)
name: CharField (max 255)
tagline: CharField (max 255)
icon_url: FK -> Image
location: OneToOne -> Location
is_high_risk: BooleanField
terms_checked: BooleanField
status: FK -> StatusType (pending/approved/rejected)
acceptance_date: DateTimeField (nullable)
deletion_date: DateTimeField (nullable)

# Many-to-Many Relations:
topics: M2M -> Topic
discussions: M2M -> Discussion
members: Through OrganizationMember
images: M2M -> Image
```

#### Event
```python
id: UUID (PK)
created_by: FK -> UserModel
orgs: FK -> Organization
groups: FK -> Group (nullable)
name: CharField (max 255)
tagline: CharField (max 255)
type: CharField (choices: 'learn', 'action')
setting: CharField (choices: 'online', 'offline')
online_location_link: URLField
offline_location: OneToOne -> Location (nullable)
is_private: BooleanField
start_time: DateTimeField
end_time: DateTimeField
terms_checked: BooleanField
creation_date: DateTimeField

# Many-to-Many Relations:
discussions: M2M -> Discussion
formats: M2M -> EventFormat
roles: M2M -> EventRole
tags: M2M -> Tag
tasks: M2M -> Task
topics: M2M -> Topic
```

#### Location
```python
id: UUID (PK)
lat: FloatField
lon: FloatField
country: CharField (max 255)
country_code: CharField (max 2)
region: CharField (max 255)
city: CharField (max 255)
address: CharField (max 255)
creation_date: DateTimeField
```

#### Image
```python
id: UUID (PK)
file_object: ImageField (upload_to=uuid_upload_name)
creation_date: DateTimeField

# Custom upload naming:
def uuid_upload_name(instance, filename):
    return f"{uuid.uuid4()}.{filename.split('.')[-1]}"
```

### Indexing Strategy

Primary indexes on:
- All UUID primary keys (automatic)
- Foreign key relations (automatic)
- `username` and `email` on UserModel (unique constraint)
- `org_name` on Organization (unique constraint)
- `creation_date` fields (for sorting)

### Data Integrity

**Constraints:**
- UUID primary keys prevent collision
- Unique constraints on usernames, emails, org names
- Foreign key constraints with CASCADE on user deletion
- Check constraints on enum fields (type, setting, status)

**Validation:**
- Model-level validation in Django models
- Serializer validation in DRF
- Database constraints as last line of defense

## API Design

### API Versioning

Current version: **v1**

All endpoints prefixed with `/v1/`:
- `/v1/auth/`
- `/v1/communities/`
- `/v1/events/`
- `/v1/content/`

### Response Format

**Convention:** camelCase (via djangorestframework-camel-case)

**Success Response:**
```json
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "name": "Climate March 2025",
  "tagline": "March for climate action",
  "startTime": "2025-06-15T14:00:00Z",
  "createdBy": {
    "id": "...",
    "username": "activist123"
  }
}
```

**Error Response:**
```json
{
  "detail": "Event Not Found."
}
```

**Validation Error:**
```json
{
  "name": ["This field is required."],
  "startTime": ["Invalid datetime format."]
}
```

### Pagination

**Format:** Page-based pagination
**Default Page Size:** 20 items
**Max Page Size:** 100 items

**Request:**
```
GET /v1/events/?page=2&page_size=20
```

**Response:**
```json
{
  "count": 145,
  "next": "http://api.activist.org/v1/events/?page=3",
  "previous": "http://api.activist.org/v1/events/?page=1",
  "results": [...]
}
```

### Filtering

Django Filter backend enables QuerySet filtering:

**Event Filters:**
- `org_id`: Filter by organization UUID
- `group_id`: Filter by group UUID
- `type`: Filter by event type (learn/action)
- `setting`: Filter by setting (online/offline)
- `start_time__gte`: Events starting after date
- `start_time__lte`: Events starting before date

**Example:**
```
GET /v1/events/?org_id=<uuid>&type=action&start_time__gte=2025-06-01
```

### Authentication

**Method:** JWT (JSON Web Tokens)

**Token Lifetime:**
- Access Token: 60 minutes
- Refresh Token: 24 hours

**Header Format:**
```
Authorization: Bearer <access_token>
```

**Endpoints:**
- `POST /v1/auth/sign_in` - Login, receive tokens
- `POST /v1/auth/token/refresh` - Refresh access token
- `POST /v1/auth/sign_out` - Logout, invalidate tokens

### Rate Limiting

- **Anonymous Users:** 150 requests/minute
- **Authenticated Users:** 200 requests/minute

### CORS Policy

**Development:**
- Allowed Origins: `http://localhost:3000`
- Allowed Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS
- Allowed Headers: Authorization, Content-Type
- Allow Credentials: True

**Production:** Configured per deployment environment

### API Documentation

**Swagger UI:** `/v1/schema/swagger-ui/`
**OpenAPI Schema:** `/v1/schema/` (JSON)
**Module Schemas:** `/v1/schema/auth/`, `/v1/schema/communities/`, etc.

Generated by drf-spectacular from code annotations:

```python
@extend_schema(
    request=EventPOSTSerializer,
    responses={
        201: EventSerializer,
        400: OpenApiResponse(response={"detail": "Failed to create event."}),
    },
)
def post(self, request: Request) -> Response:
    ...
```

## Security Architecture

### Authentication Security

**Password Storage:**
- Django's PBKDF2 algorithm with SHA256
- 600,000 iterations (Django 5.2 default)
- Unique salt per password

**Token Security:**
- JWT signed with SECRET_KEY
- HS256 algorithm
- Tokens stored client-side (localStorage)
- Refresh token rotation on refresh

**Email Verification:**
- UUID verification codes
- One-time use
- Expiration enforcement (recommended)

### Authorization

**Permission Levels:**
1. **Anonymous**: Read-only access to public resources
2. **Authenticated**: Create resources, read own data
3. **Creator**: Full CRUD on own resources
4. **Staff**: Moderate content, manage users
5. **Admin**: Full system access

**Permission Classes:**
- `IsAuthenticatedOrReadOnly`: Public read, auth write
- `IsAdminStaffCreatorOrReadOnly`: Granular write permissions
- `IsAuthenticated`: Require authentication

### Input Validation

**Frontend:**
- Zod schemas for type validation
- VeeValidate for form validation
- Sanitization directive for user content

**Backend:**
- Django REST Framework serializer validation
- Model field validation
- Custom validators for business logic

### CSRF Protection

**Development:** Trusted origins configured
**Production:** CSRF tokens required for state-changing operations
**Exception:** API uses JWT authentication (CSRF not applicable)

### SQL Injection Prevention

- **ORM Usage**: All queries through Django ORM
- **Parameterized Queries**: Django automatically parameterizes
- **No Raw SQL**: Avoid raw SQL except in controlled cases

### XSS Prevention

**Frontend:**
- Vue's automatic HTML escaping
- TipTap sanitization for rich text
- Content Security Policy headers (recommended)

**Backend:**
- Django template escaping (if used)
- API returns JSON (no HTML injection)

### File Upload Security

**Validation:**
- File type validation (Pillow for images)
- File size limits enforced
- UUID-based naming prevents path traversal

**Storage:**
- Separate media directory
- No executable permissions
- Serve through CDN in production (recommended)

### Dependency Security

**Scanning:**
- OWASP ZAP full scan workflow
- Dependabot alerts (GitHub)
- Regular dependency updates

**Supply Chain:**
- SPDX license header verification
- Pre-commit hooks for known vulnerabilities
- Locked dependency versions (yarn.lock, requirements.txt)

## Deployment Architecture

### Development Environment

```
Docker Compose (3 containers):
┌─────────────────────────────────────────┐
│  postgres:15.0                          │
│  - Port: 5433:5432                      │
│  - Volume: postgres_data                │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│  backend (Django)                       │
│  - Port: 8000:8000                      │
│  - Command: python manage.py runserver  │
│  - Depends on: db                       │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│  frontend (Nuxt)                        │
│  - Port: 3000:3000                      │
│  - Command: yarn dev                    │
└─────────────────────────────────────────┘
```

**Setup:**
```bash
docker-compose up -d
```

### Production Architecture (Recommended)

```
                      ┌──────────────────┐
                      │   Cloudflare     │
                      │   DNS + CDN      │
                      └────────┬─────────┘
                               │
                               ▼
                      ┌──────────────────┐
                      │  Load Balancer   │
                      │   (Nginx/HAProxy)│
                      └────────┬─────────┘
                               │
                 ┌─────────────┴─────────────┐
                 │                           │
                 ▼                           ▼
        ┌──────────────────┐        ┌──────────────────┐
        │   Static Assets   │        │  Django Backend  │
        │   (Netlify CDN)   │        │  (Gunicorn)      │
        │                   │        │  - Multiple      │
        │  Nuxt SSG Build   │        │    workers       │
        └───────────────────┘        └────────┬─────────┘
                                              │
                                              ▼
                                     ┌──────────────────┐
                                     │   PostgreSQL     │
                                     │   (Managed DB)   │
                                     └──────────────────┘

                                     ┌──────────────────┐
                                     │  Object Storage  │
                                     │  (S3/Cloudflare) │
                                     └──────────────────┘
```

**Components:**

1. **CDN**: Cloudflare for DDoS protection, caching
2. **Frontend**: Netlify static hosting (Nuxt SSG)
3. **Backend**: FlokiNET Iceland, Gunicorn + Nginx
4. **Database**: Managed PostgreSQL (DigitalOcean/AWS RDS)
5. **Media**: Object storage (S3/Cloudflare R2)
6. **Monitoring**: Plausible Analytics

### CI/CD Pipeline

**Pull Request Checks:**
1. Backend: Ruff format/lint, mypy, migrations, pytest (90% coverage)
2. Frontend: Prettier, ESLint, type check, Vitest
3. E2E: Playwright tests (manual trigger)
4. Security: License header check, OWASP ZAP scan
5. i18n: Translation completeness check

**Deployment:**
- Frontend: Auto-deploy to Netlify on main branch push
- Backend: Manual deployment to FlokiNET (currently)
- Database: Migration management via Django

## Performance Considerations

### Database Optimization

**Query Optimization:**
- Use `select_related()` for FK relations
- Use `prefetch_related()` for M2M relations
- Index frequently queried fields
- Pagination to limit result sets

**Connection Pooling:**
- PostgreSQL connection pooling (pgBouncer recommended)
- Django persistent connections

### Caching Strategy (Recommended)

**Redis Integration:**
- Session caching
- Query result caching
- Rate limiting counters

**CDN Caching:**
- Static assets (immutable)
- API responses (with appropriate headers)

### Frontend Performance

**Current:**
- Code splitting (Nuxt automatic)
- Lazy loading components
- Tree-shaking (Vite)
- Minification in production

**Recommended:**
- Image optimization (next-gen formats)
- Service worker for offline support
- Virtual scrolling for long lists
- Debouncing/throttling for search

### API Performance

**Current:**
- Pagination (20 items default)
- Filtering at database level
- Nested serialization (reduce round-trips)
- Rate limiting

**Recommended:**
- API response caching
- Database read replicas
- Async tasks for long operations (Celery)
- GraphQL for flexible queries (future consideration)

### Monitoring

**Recommended:**
- Application performance monitoring (APM)
- Error tracking (Sentry)
- Database query monitoring
- User analytics (Plausible)

---

## Appendices

### A. Key Design Decisions

1. **Why Nuxt.js?** - Vue 3 ecosystem, SSG/SSR flexibility, great DX
2. **Why Django?** - Mature, batteries-included, strong ORM, admin panel
3. **Why PostgreSQL?** - ACID compliance, JSON support, PostGIS for future geo features
4. **Why JWT?** - Stateless authentication, mobile-friendly, scalable
5. **Why Monorepo?** - Simplified development, shared tooling, atomic changes

### B. Future Architecture Considerations

1. **Microservices**: Extract authentication, notifications as separate services
2. **Message Queue**: RabbitMQ/Kafka for event-driven architecture
3. **WebSockets**: Real-time notifications, live updates
4. **GraphQL**: Flexible querying, reduce over-fetching
5. **ElasticSearch**: Full-text search, advanced filtering
6. **Redis**: Caching, session storage, real-time features
7. **Kubernetes**: Container orchestration for scaling

### C. Scalability Roadmap

**Phase 1 (Current)**: Monolithic deployment, single database
**Phase 2**: Add caching layer (Redis), CDN optimization
**Phase 3**: Database read replicas, async task queue
**Phase 4**: Microservices extraction, event-driven architecture
**Phase 5**: Multi-region deployment, global CDN

---

**Document Version**: 1.0
**Maintainers**: Activist.org Development Team
**Last Review**: 2025-11-17
**Next Review**: Quarterly
