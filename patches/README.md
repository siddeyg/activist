# Bug Fixes and Code Improvements - Patch Collection

**Created:** 2025-11-17
**Based on:** Comprehensive codebase analysis
**License:** AGPL-3.0-or-later

## Overview

This directory contains patch files addressing code quality issues, bugs, and TODOs identified during comprehensive codebase analysis. Each patch is self-contained and can be applied independently (though some may have dependencies).

## Patch Priority Levels

- **🔴 High Priority**: Affects functionality or causes code duplication
- **🟡 Medium Priority**: Improves UX or code quality
- **🟢 Low Priority**: Minor improvements or refactoring

## Available Patches

### 001-refactor-image-upload-composable.patch 🔴 High Priority

**Issue:** Code duplication in image upload modals
**Files Affected:**
- `frontend/app/components/modal/upload-image/ModalUploadImageOrganization.vue`
- `frontend/app/components/modal/upload-image/ModalUploadImageGroup.vue`
- `frontend/app/composables/useImageUpload.ts` (new file)

**Problem:**
The ModalUploadImageOrganization and ModalUploadImageGroup components contain nearly identical code (~100 lines, 95% overlap). The `handleUpload` function is duplicated with only minor differences (organization vs. group specific logic).

**Solution:**
Create a reusable `useImageUpload` composable that encapsulates the shared upload logic. The composable accepts the entity type, ID, images, and mutation functions as parameters, making it flexible for both organizations and groups (and potentially other entities in the future).

**Benefits:**
- Reduces codebase by ~100 lines
- Eliminates maintenance burden of updating two places
- Easier to add features (toast notifications, progress bars, etc.)
- Consistent behavior across entity types
- More testable (composable can be unit tested independently)

**Testing Required:**
- Unit tests for `useImageUpload` composable
- Integration tests for organization image upload
- Integration tests for group image upload
- Verify error handling works correctly

**Estimated Effort:** 2-3 hours (including tests)

**Application:**
```bash
cd /path/to/activist
git apply patches/001-refactor-image-upload-composable.patch
# Run tests
cd frontend && yarn test
# Manual testing recommended
```

---

### 002-add-event-form-step-validation.patch 🟡 Medium Priority

**Issue:** Missing form validation before step navigation
**Files Affected:**
- `frontend/app/pages/events/create.vue`

**Problem:**
The multi-step event creation form allows users to navigate between steps without validating their input. This leads to:
- Users discovering errors only at final submission
- Confusion about which step has errors
- Potential data loss if users navigate away
- Poor user experience

TODOs exist at lines 362 and 369 indicating this was a known issue.

**Solution:**
Add `validateCurrentStep()` function that checks form validation before allowing navigation. Integrate with VeeValidate or the existing validation system. Show toast notification if validation fails, keeping user on current step until issues are resolved.

**Benefits:**
- Better user experience
- Fewer failed submissions
- Clearer error feedback
- Guides users to fix errors step-by-step
- Reduces frustration

**Features:**
- Validates current step before moving forward
- Shows toast notification on validation failure
- Adds success/error toasts on final submission
- Dynamic step counting (prepared for future changes)
- Comprehensive error handling

**Testing Required:**
- Test navigation with valid data (should proceed)
- Test navigation with invalid data (should block)
- Test toast notifications appear correctly
- Test final submission validation
- E2E test for complete event creation flow

**Estimated Effort:** 3-4 hours (including tests)

**Application:**
```bash
cd /path/to/activist
git apply patches/002-add-event-form-step-validation.patch
# Run tests
cd frontend && yarn test
cd frontend && yarn test:e2e
```

**Note:** This patch assumes existence of a `validate()` function and `useToast()` composable. Adjust implementation if your validation approach differs.

---

### 003-add-missing-toast-notifications.patch 🟡 Medium Priority

**Issue:** Missing user feedback for group and resource creation
**Files Affected:**
- `frontend/app/pages/groups/create.vue`
- `frontend/app/pages/resources/create.vue`

**Problem:**
After successfully creating a group or resource, users receive no confirmation feedback before being redirected. TODOs at lines 145 and 146 respectively indicate this feature was planned but not implemented.

This creates uncertainty:
- Did the creation succeed?
- Is the app processing?
- Should I wait or click again?

**Solution:**
Add toast notifications for both success and error cases:
- Success: "Group/Resource created successfully!"
- Error: "Failed to create. Please try again."

**Benefits:**
- Clear user feedback
- Professional user experience
- Reduces user anxiety
- Consistent with other parts of the application
- Helps with debugging (error toasts)

**Features:**
- Success toast with entity name
- Error toast with retry suggestion
- Internationalization support (i18n keys)
- Graceful error handling

**Testing Required:**
- Test successful group creation shows toast
- Test successful resource creation shows toast
- Test failed creation shows error toast
- Test toast messages are readable
- Verify i18n keys work (or fallback to English)

**Estimated Effort:** 1-2 hours (including tests)

**Application:**
```bash
cd /path/to/activist
git apply patches/003-add-missing-toast-notifications.patch
# Run tests
cd frontend && yarn test
```

**Note:** Ensure the i18n keys are added to all language files:
```json
{
  "i18n.pages.groups.create.success": "Gruppe erfolgreich erstellt!",
  "i18n.pages.groups.create.error": "Fehler beim Erstellen der Gruppe.",
  "i18n.pages.resources.create.success": "Ressource erfolgreich erstellt!",
  "i18n.pages.resources.create.error": "Fehler beim Erstellen der Ressource."
}
```

---

## How to Apply Patches

### Using Git Apply

```bash
# Navigate to repository root
cd /path/to/activist

# Apply a single patch
git apply patches/001-refactor-image-upload-composable.patch

# Check if patch can be applied (dry run)
git apply --check patches/001-refactor-image-upload-composable.patch

# Apply with 3-way merge (helpful if conflicts)
git apply -3 patches/001-refactor-image-upload-composable.patch

# Apply all patches in order
for patch in patches/*.patch; do
  git apply "$patch"
done
```

### Using Git AM (Creates Commits)

```bash
# Apply patch and create commit with patch metadata
git am patches/001-refactor-image-upload-composable.patch

# If conflicts occur
git am --abort  # Cancel
# OR
git am --skip   # Skip this patch
# OR
git am --resolved  # After manually resolving conflicts
```

### Manual Application

If patches don't apply cleanly due to codebase changes:

1. Read the patch file to understand changes
2. Manually implement the changes in your editor
3. Follow the pattern shown in the patch
4. Run tests to verify

## Testing After Applying Patches

### Frontend Tests

```bash
cd frontend

# Run all unit tests
yarn test

# Run with coverage
yarn test:coverage

# Run specific test file
yarn test path/to/test.spec.ts

# Run E2E tests
yarn test:e2e
```

### Backend Tests

```bash
cd backend

# Run all tests
pytest

# Run with coverage
pytest --cov

# Run specific test file
pytest path/to/test_file.py
```

### Linting

```bash
# Frontend
cd frontend
yarn lint
yarn prettier
yarn typecheck

# Backend
cd backend
ruff format .
ruff check .
mypy .
```

### Pre-commit Hooks

```bash
# Run all pre-commit hooks
pre-commit run --all-files
```

## Additional Improvements Not Included in Patches

These issues were identified but require more extensive changes:

### High Priority (Future Patches)

1. **Captcha Integration** (`frontend/app/pages/auth/sign-in.vue:101`)
   - Complexity: High
   - Requires: Backend integration, hCaptcha/Turnstile account
   - Effort: 4-6 hours

2. **Component Refactoring** (`CardTopicSelection.vue:106`)
   - Extract logic to composable
   - Effort: 2-3 hours

3. **Cluster Map Refactoring** (`useClusterMap.ts:116`)
   - Break complex function into smaller parts
   - Effort: 2-3 hours

### Medium Priority (Future Consideration)

4. **Backend Query Optimization**
   - Add `select_related()` and `prefetch_related()`
   - Reduce N+1 query problems
   - Effort: 4-6 hours

5. **Redis Caching Implementation**
   - Already planned (see backend/REDIS_IMPLEMENTATION.md)
   - Effort: 8-12 hours

6. **E2E Tests in CI**
   - Enable automatic E2E testing in pull requests
   - Effort: 2-3 hours

## Contributing

### Creating New Patches

1. Make your changes on a clean branch
2. Generate patch:
   ```bash
   git format-patch origin/main --stdout > patches/004-description.patch
   ```
3. Document the patch in this README
4. Test thoroughly

### Patch Format

Follow this structure:
```
From: Your Name <email@example.com>
Date: Day, DD Mon YYYY HH:MM:SS +0000
Subject: [PATCH] Brief description

Detailed explanation of:
- Issue
- Solution
- Benefit

Files changed:
- List of modified files
```

## Version History

| Patch | Version | Date | Status |
|-------|---------|------|--------|
| 001 | 1.0 | 2025-11-17 | Ready to apply |
| 002 | 1.0 | 2025-11-17 | Ready to apply |
| 003 | 1.0 | 2025-11-17 | Ready to apply |

## Support

- **Questions**: Open a GitHub Discussion
- **Issues with patches**: Report in GitHub Issues with "patch" label
- **Patch requests**: Open an issue with "enhancement" label

## License

All patches in this directory are licensed under AGPL-3.0-or-later, consistent with the main project license.

---

**Created by:** Comprehensive Codebase Analysis
**Maintained by:** Activist.org Development Team
**Last Updated:** 2025-11-17
