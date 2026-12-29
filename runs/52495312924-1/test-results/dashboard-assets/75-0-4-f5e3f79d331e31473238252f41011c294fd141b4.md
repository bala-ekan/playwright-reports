# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/login.spec.ts >> Authentication >> masks the password input
- Location: tests/ui/login.spec.ts:26:3

# Error details

```
Error: expect(locator).toHaveAttribute(expected) failed

Locator: getByTestId('login-password')
Expected: "password"
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toHaveAttribute" getByTestId('login-password') with timeout 10000ms
  - waiting for getByTestId('login-password')

```

```yaml
- text: Please wait while your request is being verified...
```

# Test source

```ts
  1  | import { test, expect } from '../../src/fixtures/test.ts';
  2  | test.describe('Authentication', { tag: ['@regression'] }, () => {
  3  |   test(
  4  |     'rejects unknown credentials',
  5  |     {
  6  |       tag: '@smoke',
  7  |       annotation: {
  8  |         type: 'scenario',
  9  |         description: 'Automation Exercise test case 3',
  10 |       },
  11 |     },
  12 |     async ({ loginPage, invalidCredentials }) => {
  13 |       await test.step('Arrange: open the sign-in form', async () => {
  14 |         await loginPage.navigate();
  15 |         await expect(loginPage.heading).toBeVisible();
  16 |       });
  17 |       await test.step('Act: submit credentials for a unique nonexistent account', async () => {
  18 |         await loginPage.signIn(invalidCredentials);
  19 |       });
  20 |       await test.step('Assert: authentication is rejected without establishing a user session', async () => {
  21 |         await expect(loginPage.error).toBeVisible();
  22 |         await expect(loginPage.session.user).toHaveCount(0);
  23 |       });
  24 |     },
  25 |   );
  26 |   test('masks the password input', async ({ loginPage }) => {
  27 |     await loginPage.navigate();
> 28 |     await expect(loginPage.password.locator).toHaveAttribute(
     |                                              ^ Error: expect(locator).toHaveAttribute(expected) failed
  29 |       'type',
  30 |       'password',
  31 |     );
  32 |     await expect(loginPage.email.locator).toHaveAttribute('type', 'email');
  33 |   });
  34 | });
  35 | 
```