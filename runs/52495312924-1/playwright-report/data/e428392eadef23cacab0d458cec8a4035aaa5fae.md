# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/catalog.spec.ts >> search with no matching product returns no results
- Location: tests/ui/catalog.spec.ts:17:1

# Error details

```
TimeoutError: locator.fill: Timeout 15000ms exceeded.
Call log:
  - waiting for getByPlaceholder('Search Product')
    - waiting for "https://automationexercise.com/products" navigation to finish...
    - navigated to "https://automationexercise.com/products"

```

# Page snapshot

```yaml
- generic [active] [ref=f2e1]: Please wait while your request is being verified...
```

# Test source

```ts
  1  | import { test, type Locator } from '@playwright/test';
  2  | import type { LogSink } from '../logging/log-sink.ts';
  3  | export class Element {
  4  |   readonly locator: Locator;
  5  |   private readonly name: string;
  6  |   private readonly logger: LogSink;
  7  |   constructor(locator: Locator, name: string, logger: LogSink) {
  8  |     this.locator = locator;
  9  |     this.name = name;
  10 |     this.logger = logger;
  11 |   }
  12 |   async click(): Promise<void> {
  13 |     await test.step(`Click ${this.name}`, async () => {
  14 |       this.logger.info('ui.click', { element: this.name });
  15 |       await this.locator.click();
  16 |     });
  17 |   }
  18 |   async fill(value: string): Promise<void> {
  19 |     await test.step(`Fill ${this.name}`, async () => {
  20 |       this.logger.info('ui.fill', { element: this.name });
> 21 |       await this.locator.fill(value);
     |                          ^ TimeoutError: locator.fill: Timeout 15000ms exceeded.
  22 |     });
  23 |   }
  24 | }
  25 | 
```