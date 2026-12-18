# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: api/catalog.spec.ts >> Catalogue API contracts >> login with unknown credentials returns application code 404
- Location: tests/api/catalog.spec.ts:56:3

# Error details

```
ApiError: API decode failure; request=eda4e5ee-4629-4878-9da5-88ab39adc966; HTTP=200
```

# Test source

```ts
  1  | import { randomUUID } from 'node:crypto';
  2  | import { performance } from 'node:perf_hooks';
  3  | import type { z } from 'zod';
  4  | import type {
  5  |   HttpMethod,
  6  |   HttpTransport,
  7  |   HttpResponse,
  8  | } from './http-transport.ts';
  9  | import type { LogSink } from '../logging/log-sink.ts';
  10 | import { ApiError } from './api-error.ts';
  11 | 
  12 | export type ApiOperation<T> = Readonly<{
  13 |   method: HttpMethod;
  14 |   path: string;
  15 |   form?: Readonly<Record<string, string>>;
  16 |   expectedStatus?: number;
  17 |   schema: z.ZodType<T>;
  18 | }>;
  19 | export class ApiClient {
  20 |   private readonly transport: HttpTransport;
  21 |   private readonly logger: LogSink;
  22 |   constructor(transport: HttpTransport, logger: LogSink) {
  23 |     this.transport = transport;
  24 |     this.logger = logger;
  25 |   }
  26 |   async execute<T>(operation: ApiOperation<T>): Promise<T> {
  27 |     const requestId = randomUUID();
  28 |     const started = performance.now();
  29 |     let response: HttpResponse | undefined;
  30 |     let failure: ApiError | undefined;
  31 |     let result: { data: T } | undefined;
  32 |     try {
  33 |       const origin = 'https://transport.invalid';
  34 |       const url = new URL(operation.path, origin);
  35 |       if (
  36 |         !operation.path.startsWith('/') ||
  37 |         operation.path.startsWith('//') ||
  38 |         url.origin !== origin ||
  39 |         url.search ||
  40 |         url.hash ||
  41 |         operation.path.includes('\\')
  42 |       ) {
  43 |         throw new ApiError('request', requestId);
  44 |       }
  45 |       response = await this.transport.send({
  46 |         method: operation.method,
  47 |         path: operation.path,
  48 |         headers: { 'X-Test-Request-Id': requestId },
  49 |         ...(operation.form ? { form: operation.form } : {}),
  50 |       });
  51 |       if (response.status !== (operation.expectedStatus ?? 200))
  52 |         throw new ApiError('status', requestId, response.status);
  53 |       let payload: unknown;
  54 |       try {
  55 |         payload = await response.json();
  56 |       } catch {
> 57 |         throw new ApiError('decode', requestId, response.status);
     |               ^ ApiError: API decode failure; request=eda4e5ee-4629-4878-9da5-88ab39adc966; HTTP=200
  58 |       }
  59 |       const parsed = operation.schema.safeParse(payload);
  60 |       if (!parsed.success)
  61 |         throw new ApiError('contract', requestId, response.status);
  62 |       this.logger.info('api.completed', {
  63 |         requestId,
  64 |         method: operation.method,
  65 |         status: response.status,
  66 |         durationMs: Math.round(performance.now() - started),
  67 |       });
  68 |       result = { data: parsed.data };
  69 |     } catch (error) {
  70 |       const safe =
  71 |         error instanceof ApiError
  72 |           ? error
  73 |           : new ApiError('transport', requestId);
  74 |       this.logger.error('api.failed', {
  75 |         requestId,
  76 |         kind: safe.kind,
  77 |         status: safe.status,
  78 |         durationMs: Math.round(performance.now() - started),
  79 |       });
  80 |       failure = safe;
  81 |     } finally {
  82 |       if (response) {
  83 |         try {
  84 |           await response.dispose();
  85 |         } catch {
  86 |           this.logger.error('api.dispose_failed', { requestId });
  87 |           failure ??= new ApiError('dispose', requestId);
  88 |         }
  89 |       }
  90 |     }
  91 |     if (failure) throw failure;
  92 |     if (!result) throw new ApiError('transport', requestId);
  93 |     return result.data;
  94 |   }
  95 | }
  96 | 
```