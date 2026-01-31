# 17 - End-to-End Testing with Playwright

## Overview

E2E tests verify that **user journeys from BusinessLogic.md work in the browser**. Every user journey defined in requirements becomes a Playwright test that runs against the Docker stack.

```
BusinessLogic.md          Playwright Test           Docker Stack
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│ User Journey:   │      │ test('journey', │      │ Frontend        │
│ 1. Login        │ ───► │   login()       │ ───► │ Keycloak        │
│ 2. Create item  │      │   create()      │      │ Engine API      │
│ 3. Verify state │      │   expect()      │      │ Database        │
└─────────────────┘      └─────────────────┘      └─────────────────┘
```

## When to Write E2E Tests

- **After** frontend builds successfully (Checkpoint 3)
- **Before** declaring the application complete
- Tests run against the full Docker stack with real Keycloak authentication

## Project Structure

```
frontend/
├── e2e/
│   ├── auth.setup.ts           # Keycloak login helper
│   ├── journey-*.spec.ts       # One file per user journey
│   └── helpers/
│       └── api.ts              # Optional API helpers for setup
├── playwright.config.ts
└── package.json                # With test:e2e script
```

---

## Setup

### 1. Install Playwright

```bash
cd frontend
npm install -D @playwright/test
npx playwright install chromium
```

### 2. Create Configuration

`frontend/playwright.config.ts`:
```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',

  // User journeys run sequentially (they may depend on shared state)
  fullyParallel: false,
  workers: 1,

  // Retry once on failure
  retries: 1,

  // Reporter
  reporter: [
    ['html', { open: 'never' }],
    ['list']
  ],

  use: {
    // Base URL - frontend dev server or Docker nginx
    baseURL: process.env.BASE_URL || 'http://localhost:5173',

    // Capture evidence on failure
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',

    // Reasonable timeouts
    actionTimeout: 10000,
    navigationTimeout: 30000,
  },

  projects: [
    {
      name: 'chromium',
      use: { browserName: 'chromium' },
    },
  ],

  // Optional: Start dev server if not running
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:5173',
    reuseExistingServer: true,
    timeout: 120000,
  },

  // Global timeout per test
  timeout: 60000,
});
```

### 3. Add npm Scripts

`frontend/package.json`:
```json
{
  "scripts": {
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui",
    "test:e2e:debug": "playwright test --debug",
    "test:e2e:report": "playwright show-report"
  }
}
```

---

## Keycloak Authentication Helper

All NPL apps use Keycloak for authentication. Create a reusable login helper.

`frontend/e2e/auth.setup.ts`:
```typescript
import { Page, Browser, BrowserContext } from '@playwright/test';

const KEYCLOAK_URL = process.env.KEYCLOAK_URL || 'http://localhost:11000';

/**
 * Login to application via Keycloak
 *
 * IMPORTANT: Keycloak's PatternFly UI has a "Show password" button with
 * aria-label="Show password". Using getByLabel(/password/i) matches both
 * the input AND the button, causing strict mode violations.
 * Always use specific selectors: #username, #password, #kc-login
 */
export async function login(page: Page, email: string, password: string): Promise<void> {
  // Navigate to app (triggers redirect to Keycloak if not authenticated)
  await page.goto('/');

  // Check if already logged in
  const userMenu = page.locator('[data-testid="user-menu"], [data-testid="logout-button"]');
  if (await userMenu.isVisible({ timeout: 2000 }).catch(() => false)) {
    console.log('Already logged in');
    return;
  }

  // Click sign in button if on landing page
  const signInButton = page.getByRole('button', { name: /sign in/i });
  if (await signInButton.isVisible({ timeout: 2000 }).catch(() => false)) {
    await signInButton.click();
  }

  // Wait for Keycloak login page
  await page.waitForSelector('#username', { timeout: 15000 });

  // Fill credentials using Keycloak-specific selectors
  await page.locator('#username').fill(email);
  await page.locator('#password').fill(password);

  // Submit login form
  await page.locator('#kc-login').click();

  // Wait for redirect back to application
  await page.waitForURL(url => !url.toString().includes('/realms/'), { timeout: 15000 });
}

/**
 * Logout from application
 */
export async function logout(page: Page): Promise<void> {
  const userMenu = page.locator('[data-testid="user-menu"]');
  if (await userMenu.isVisible({ timeout: 2000 }).catch(() => false)) {
    await userMenu.click();
    await page.getByRole('menuitem', { name: /logout|sign out/i }).click();
    // Wait for redirect to login page or home
    await page.waitForURL(url =>
      url.toString().includes('/realms/') || url.pathname === '/'
    );
  }
}

/**
 * Create a new browser context with a logged-in user
 * Useful for multi-user journey tests
 */
export async function loginAs(
  browser: Browser,
  email: string,
  password: string
): Promise<Page> {
  const context = await browser.newContext();
  const page = await context.newPage();
  await login(page, email, password);
  return page;
}

/**
 * Get test users from environment or defaults
 * Override in .env or CI environment
 */
export const TEST_USERS = {
  user1: {
    email: process.env.TEST_USER1_EMAIL || 'user1@example.com',
    password: process.env.TEST_USER1_PASSWORD || 'welcome',
  },
  user2: {
    email: process.env.TEST_USER2_EMAIL || 'user2@example.com',
    password: process.env.TEST_USER2_PASSWORD || 'welcome',
  },
  // Add more roles as needed
};
```

---

## Writing Journey Tests

### Pattern: One File Per User Journey

Each user journey from `BusinessLogic.md` gets its own test file.

`frontend/e2e/journey-[name].spec.ts`:
```typescript
import { test, expect } from '@playwright/test';
import { login, loginAs, TEST_USERS } from './auth.setup';

/**
 * User Journey: [Copy name from BusinessLogic.md]
 *
 * Actor: [Role from BusinessLogic.md]
 * Precondition: [State from BusinessLogic.md]
 *
 * Steps:
 * 1. [Step from BusinessLogic.md]
 * 2. [Step from BusinessLogic.md]
 * 3. [Step from BusinessLogic.md]
 *
 * Postcondition: [Expected state]
 *
 * Acceptance Criteria: AC-X.X, AC-X.X
 */
test.describe('Journey: [Name]', () => {
  // Sequential execution - steps depend on each other
  test.describe.configure({ mode: 'serial' });

  test('complete user journey', async ({ page }) => {
    // ========== STEP 1: Login as actor ==========
    await login(page, TEST_USERS.user1.email, TEST_USERS.user1.password);

    // ========== STEP 2: [Action from BusinessLogic.md] ==========
    // Navigate to the right page
    await page.click('nav >> text=Section Name');

    // Perform the action
    await page.click('button:has-text("Create New")');

    // Fill form
    await page.fill('[name="fieldName"]', 'test value');
    await page.selectOption('[name="dropdown"]', 'option1');

    // Submit
    await page.click('button:has-text("Submit")');

    // ========== STEP 3: Verify outcome ==========
    // Wait for navigation/update
    await expect(page).toHaveURL(/\/detail\//);

    // Verify the state
    await expect(page.locator('[data-testid="status"]')).toHaveText('Active');

    // ========== Acceptance Criteria Verification ==========
    // AC-X.X: [Description]
    await expect(page.locator('.success-message')).toBeVisible();
  });
});
```

### Pattern: Multi-User Journey

When a journey involves multiple actors (e.g., one creates, another approves):

```typescript
import { test, expect, Browser } from '@playwright/test';
import { loginAs, TEST_USERS } from './auth.setup';

test.describe('Journey: Create and Approve', () => {
  test('user1 creates, user2 approves', async ({ browser }) => {
    // ========== User 1: Create ==========
    const user1Page = await loginAs(browser, TEST_USERS.user1.email, TEST_USERS.user1.password);

    await user1Page.click('button:has-text("Create")');
    await user1Page.fill('[name="title"]', 'Test Item');
    await user1Page.click('button:has-text("Submit")');

    // Get the created item ID from URL
    await expect(user1Page).toHaveURL(/\/detail\/(.+)/);
    const itemId = user1Page.url().split('/').pop();

    // Close user1's session
    await user1Page.context().close();

    // ========== User 2: Approve ==========
    const user2Page = await loginAs(browser, TEST_USERS.user2.email, TEST_USERS.user2.password);

    // Navigate to the item
    await user2Page.goto(`/detail/${itemId}`);

    // Approve it
    await user2Page.click('button:has-text("Approve")');

    // Verify final state
    await expect(user2Page.locator('[data-testid="status"]')).toHaveText('Approved');

    await user2Page.context().close();
  });
});
```

### Pattern: State-Dependent Steps

When later steps depend on earlier steps:

```typescript
test.describe('Journey: Full Lifecycle', () => {
  test.describe.configure({ mode: 'serial' });

  let itemId: string;

  test('step 1: create item', async ({ page }) => {
    await login(page, TEST_USERS.user1.email, TEST_USERS.user1.password);
    await page.click('button:has-text("Create")');
    // ... fill form ...
    await page.click('button:has-text("Submit")');

    // Store ID for next test
    await expect(page).toHaveURL(/\/detail\/(.+)/);
    itemId = page.url().split('/').pop()!;
  });

  test('step 2: update item', async ({ page }) => {
    await login(page, TEST_USERS.user1.email, TEST_USERS.user1.password);
    await page.goto(`/detail/${itemId}`);
    await page.click('button:has-text("Edit")');
    // ... make changes ...
    await page.click('button:has-text("Save")');
  });

  test('step 3: complete item', async ({ page }) => {
    await login(page, TEST_USERS.user1.email, TEST_USERS.user1.password);
    await page.goto(`/detail/${itemId}`);
    await page.click('button:has-text("Complete")');
    await expect(page.locator('[data-testid="status"]')).toHaveText('Completed');
  });
});
```

---

## Common Patterns

### Waiting for API Responses

```typescript
// Wait for specific API call to complete
await Promise.all([
  page.waitForResponse(response =>
    response.url().includes('/api/items') && response.status() === 200
  ),
  page.click('button:has-text("Save")'),
]);
```

### Handling Loading States

```typescript
// Wait for loading spinner to disappear
await page.locator('[data-testid="loading"]').waitFor({ state: 'hidden' });

// Or wait for content to appear
await expect(page.locator('[data-testid="content"]')).toBeVisible();
```

### Table Interactions

```typescript
// Click on a row containing specific text
await page.locator('tr', { hasText: 'Item Name' }).click();

// Find button in specific row
await page.locator('tr', { hasText: 'Item Name' })
  .locator('button:has-text("Edit")')
  .click();
```

### Form Validation Errors

```typescript
// Submit invalid form
await page.click('button:has-text("Submit")');

// Verify error message
await expect(page.locator('.error-message')).toHaveText('Field is required');
```

### Modal/Dialog Interactions

```typescript
// Wait for modal to open
await page.click('button:has-text("Delete")');
await expect(page.locator('[role="dialog"]')).toBeVisible();

// Confirm in modal
await page.locator('[role="dialog"]').locator('button:has-text("Confirm")').click();

// Wait for modal to close
await expect(page.locator('[role="dialog"]')).not.toBeVisible();
```

---

## Running Tests

### Local Development

```bash
# Ensure Docker stack is running
make up

# Run all E2E tests
cd frontend && npm run test:e2e

# Run with UI (for debugging)
cd frontend && npm run test:e2e:ui

# Run specific test file
cd frontend && npx playwright test e2e/journey-create.spec.ts

# Debug mode (step through)
cd frontend && npm run test:e2e:debug
```

### CI/CD

```yaml
# Example GitHub Actions
e2e-tests:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4

    - name: Start Docker stack
      run: make up

    - name: Wait for services
      run: ./scripts/wait-for-services.sh

    - name: Install Playwright
      run: cd frontend && npm ci && npx playwright install chromium

    - name: Run E2E tests
      run: cd frontend && npm run test:e2e

    - name: Upload test report
      if: failure()
      uses: actions/upload-artifact@v4
      with:
        name: playwright-report
        path: frontend/playwright-report/
```

---

## Debugging Failed Tests

### View Report

```bash
cd frontend && npm run test:e2e:report
```

Opens HTML report with:
- Screenshots of failures
- Video recordings
- Trace viewer for step-by-step debugging

### Trace Viewer

```bash
cd frontend && npx playwright show-trace trace.zip
```

### Debug Mode

```bash
cd frontend && npx playwright test --debug
```

Opens browser with Playwright Inspector for stepping through.

---

## Best Practices

### DO

- ✅ One test file per user journey
- ✅ Use `data-testid` attributes for reliable selectors
- ✅ Document which acceptance criteria each test covers
- ✅ Use descriptive test names matching BusinessLogic.md
- ✅ Clean up test data when possible
- ✅ Use specific Keycloak selectors (`#username`, `#password`, `#kc-login`)

### DON'T

- ❌ Use flaky selectors (nth-child, complex CSS)
- ❌ Hard-code wait times (`page.waitForTimeout`)
- ❌ Test implementation details (test behavior, not internals)
- ❌ Share state between unrelated tests
- ❌ Use `getByLabel(/password/i)` with Keycloak (matches multiple elements)

---

## Checklist

Before declaring E2E testing complete:

- [ ] Playwright is installed and configured
- [ ] Auth helper works with Keycloak
- [ ] Each user journey from BusinessLogic.md has a test file
- [ ] All acceptance criteria are covered by tests
- [ ] All tests pass: `npm run test:e2e`
- [ ] Test report is clean (no skipped tests)
