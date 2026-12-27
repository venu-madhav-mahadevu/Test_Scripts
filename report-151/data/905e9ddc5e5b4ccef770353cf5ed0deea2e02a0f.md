# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: smoke.spec.ts >> Smoke @smoke >> Logo links back to homepage
- Location: tests/smoke.spec.ts:15:7

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: locator('a[href*="/en-us"]').first()
Expected: visible
Timeout: 5000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" with timeout 5000ms
  - waiting for locator('a[href*="/en-us"]').first()

```

```yaml
- heading "Access Denied" [level=1]
- text: You don't have permission to access "http://www.dell.com/en-us/shop/lp/sitemap" on this server.
- paragraph: "Reference #18.3cf00f17.1798360545.124fd736"
- paragraph: https://errors.edgesuite.net/18.3cf00f17.1798360545.124fd736
```

# Test source

```ts
  1  | import { test, expect } from '@playwright/test';
  2  | 
  3  | test.describe('Smoke @smoke', () => {
  4  |   test('Homepage loads successfully', async ({ page }) => {
  5  |     const response = await page.goto('https://www.dell.com/en-us');
  6  |     expect(response?.status()).toBeLessThan(400);
  7  |   });
  8  | 
  9  |   test('Footer is visible', async ({ page }) => {
  10 |     await page.goto('https://www.dell.com/en-us');
  11 |     const footer = page.locator('footer').first();
  12 |     await expect(footer).toBeVisible();
  13 |   });
  14 | 
  15 |   test('Logo links back to homepage', async ({ page }) => {
  16 |     await page.goto('https://www.dell.com/en-us/lp/sitemap');
  17 |     const logo = page.locator('a[href*="/en-us"]').first();
> 18 |     await expect(logo).toBeVisible();
     |                        ^ Error: expect(locator).toBeVisible() failed
  19 |   });
  20 | 
  21 |   test('Support page is reachable', async ({ page }) => {
  22 |     const response = await page.goto('https://www.dell.com/support');
  23 |     expect(response?.status()).toBeLessThan(400);
  24 |   });
  25 | });
  26 | 
```