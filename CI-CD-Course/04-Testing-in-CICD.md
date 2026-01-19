# 📖 Module 4: Testing in CI/CD

> Implementing automated testing strategies in your pipeline

---

## 🎯 Learning Objectives

- Understand the testing pyramid
- Implement unit, integration, and E2E tests
- Configure test coverage thresholds
- Set up testing in CI workflows

---

## 4.1 The Testing Pyramid

```
                    /\
                   /  \
                  / E2E\         ← Few, slow, expensive
                 /──────\
                /        \
               / Integra- \      ← Some, medium speed
              /   tion     \
             /──────────────\
            /                \
           /    Unit Tests    \   ← Many, fast, cheap
          /────────────────────\
```

| Level | Count | Speed | Cost |
|-------|-------|-------|------|
| E2E | Few | Slow | High |
| Integration | Some | Medium | Medium |
| Unit | Many | Fast | Low |

---

## 4.2 Unit Tests

Test individual functions in isolation.

### Example (Jest)

```javascript
// calculator.js
function add(a, b) {
  return a + b;
}

// calculator.test.js
describe('Calculator', () => {
  test('adds 1 + 2 to equal 3', () => {
    expect(add(1, 2)).toBe(3);
  });

  test('adds negative numbers', () => {
    expect(add(-1, -1)).toBe(-2);
  });
});
```

### CI Configuration

```yaml
jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run test:unit
```

---

## 4.3 Integration Tests

Test how multiple units work together.

### Example

```javascript
describe('User Service', () => {
  test('creates user and sends email', async () => {
    const user = await userService.create({
      email: 'test@example.com',
      name: 'Test User'
    });
    
    expect(user.id).toBeDefined();
    expect(emailService.sent).toContainEqual({
      to: 'test@example.com',
      subject: 'Welcome!'
    });
  });
});
```

### CI with Database Service

```yaml
jobs:
  integration:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:integration
        env:
          DATABASE_URL: postgresql://postgres:test@localhost:5432/test
```

---

## 4.4 End-to-End (E2E) Tests

Test the entire application from user perspective.

### Example (Playwright)

```javascript
test('user can log in', async ({ page }) => {
  await page.goto('https://myapp.com/login');
  
  await page.fill('[name="email"]', 'user@example.com');
  await page.fill('[name="password"]', 'password123');
  await page.click('button[type="submit"]');
  
  await expect(page).toHaveURL('/dashboard');
  await expect(page.locator('h1')).toHaveText('Welcome!');
});
```

### CI Configuration

```yaml
jobs:
  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run test:e2e
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

---

## 4.5 Code Coverage

### What is Coverage?

- **Line coverage** - % of lines executed
- **Branch coverage** - % of if/else branches tested
- **Function coverage** - % of functions called

### Jest Configuration

```javascript
// jest.config.js
module.exports = {
  collectCoverage: true,
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    }
  }
};
```

### CI with Coverage

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test -- --coverage
      - uses: codecov/codecov-action@v3
```

---

## 4.6 Complete Testing Pipeline

```yaml
name: Test Suite

on: [push, pull_request]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run test:unit -- --coverage
      - uses: codecov/codecov-action@v3

  integration-tests:
    runs-on: ubuntu-latest
    needs: unit-tests
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run test:integration
        env:
          DATABASE_URL: postgresql://postgres:test@localhost:5432/test

  e2e-tests:
    runs-on: ubuntu-latest
    needs: integration-tests
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run test:e2e
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: test-results
          path: playwright-report/
```

---

## 4.7 Testing Best Practices

| Do ✅ | Don't ❌ |
|-------|---------|
| Write tests before fixing bugs | Skip tests to deploy faster |
| Keep tests independent | Have tests depend on each other |
| Use meaningful test names | Use vague names like `test1` |
| Test behavior, not implementation | Test private methods |
| Mock external dependencies | Call real external APIs |
| Fix flaky tests immediately | Ignore flaky tests |

---

## 📝 Module Summary

- Follow the testing pyramid
- Unit tests are fast and many
- Integration tests verify components work together
- E2E tests verify user flows
- Aim for 80%+ code coverage

---

**Next:** [Module 5: Building and Artifacts](./05-Building-and-Artifacts.md)
