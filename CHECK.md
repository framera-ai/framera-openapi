# Check against the code

Source: `ai-video-api` at `a2bb981` (same `/v1` code as `origin/main`). Routes are in `src/routes/v1.ts`. The product creates are registered there by `createRoute(path, operation)` (lines 401-411), and their bodies are validated with `SCHEMAS[operation]` in `src/developer/products.ts`. The job object comes from `presentLive` in `src/developer/jobs.ts`, the error body from `apiErrorBody`/`sendApiError` in `src/developer/api.ts`, and uploads from `createUpload` in `src/developer/inputs.ts`. Field names were cross-checked against `framera-sdk/src/index.ts` (1.0.2).

## Endpoints in the spec (29)

| Method | Path | operationId | In code (`src/routes/v1.ts`) |
| --- | --- | --- | --- |
| GET | /v1/models | listModels | yes, line 167 |
| POST | /v1/quotes | createQuote | yes, line 309 |
| POST | /v1/quotes/video | createVideoQuote (deprecated) | yes, line 326 |
| POST | /v1/quotes/image | createImageQuote (deprecated) | yes, line 362 |
| POST | /v1/videos | createVideo | yes, line 401 (`SCHEMAS.video`) |
| POST | /v1/avatars | createAvatar | yes, line 402 (`SCHEMAS.avatar`) |
| POST | /v1/ugc | createUgc | yes, line 403 (`SCHEMAS.ugc`) |
| POST | /v1/images | createImage | yes, line 404 (`SCHEMAS.image`) |
| POST | /v1/tools/upscale | upscaleImage | yes, line 405 (`SCHEMAS.upscale`) |
| POST | /v1/tools/remove-background | removeBackground | yes, line 406 (`SCHEMAS['remove-background']`) |
| POST | /v1/tools/inpaint | inpaintImage | yes, line 407 (`SCHEMAS.inpaint`) |
| POST | /v1/audio/speech | createSpeech | yes, line 408 (`SCHEMAS.speech`) |
| POST | /v1/audio/voice-change | changeVoice | yes, line 409 (`SCHEMAS['voice-change']`) |
| POST | /v1/audio/translate | translateAudio | yes, line 410 (`SCHEMAS.translate`) |
| POST | /v1/swap | createSwap | yes, line 411 (`SCHEMAS.swap`) |
| POST | /v1/uploads | createUpload | yes, line 423 |
| GET | /v1/jobs | listJobs | yes, line 460 |
| GET | /v1/jobs/{id} | getJob | yes, line 441 |
| POST | /v1/jobs/{id}/cancel | cancelJob | yes, line 475 |
| GET | /v1/balance | getBalance | yes, line 493 |
| GET | /v1/webhook-secret | getWebhookSecret | yes, line 512 |
| POST | /v1/webhook-endpoints | createWebhookEndpoint | yes, line 541 |
| GET | /v1/webhook-endpoints | listWebhookEndpoints | yes, line 556 |
| GET | /v1/webhook-endpoints/{id} | getWebhookEndpoint | yes, line 563 |
| POST | /v1/webhook-endpoints/{id} | updateWebhookEndpoint | yes, line 573 |
| DELETE | /v1/webhook-endpoints/{id} | deleteWebhookEndpoint | yes, line 587 |
| POST | /v1/webhook-endpoints/{id}/roll-secret | rollWebhookEndpointSecret | yes, line 597 |
| GET | /v1/events | listEvents | yes, line 609 |
| GET | /v1/events/{id} | getEvent | yes, line 625 |

The spec also has a `webhooks.event` entry (OpenAPI 3.1) describing the signed POST we send to your server (`Framera-Signature: t=…,v1=…`, from `src/developer/webhooks.ts`). It is not an API endpoint.

## Left out

- `GET /v1/credits` (line 501): kept from the first version. It returns framera.ai studio credits, which developer API prices never use. It is not in the SDK or the developer docs.

No other `/v1` route exists in `src/` (searched for `'/v1/`).

## Behaviour notes the spec follows

- Creates answer `201` with the job, or `200` when an `Idempotency-Key` replays the first response (`idempotent` in `src/developer/api.ts`). A different body with the same key, or the first request still running, is a `409 idempotency_conflict`.
- `401` errors come before the rate limiter, so they carry no `X-RateLimit-*` headers. Checked live with no key (`Please sign in`) and a fake key (`Invalid or revoked API key`). No real key was used.
- Errors per operation list only the statuses that operation can return, chosen from 400/401/402/403/404/409/422/429/500/503.
- No prices or dollar amounts appear in the spec. Money fields have no example values. In the Postman examples, amounts are `"<number>"` placeholders.
- No `license` in `info` (the API itself is not MIT-licensed). The repo's LICENSE covers the spec files.

## Lint

`npx -y @redocly/cli@1.25.11 lint openapi.yaml` (built-in recommended rules): **valid, 0 errors, 1 warning**.

- `info-license`: "Info object should contain `license` field." This is intentional (see above).

## Postman

The collection was generated with `npx -y openapi-to-postmanv2@4.24.0 -s openapi.yaml -o postman/framera-api.postman_collection.json -p -O folderStrategy=Tags,requestParametersResolution=Example,parametersResolution=Example`. In 4.24 `requestParametersResolution` alone did not pick up the examples, so `parametersResolution=Example` was added.

It was then post-processed to use `{{baseUrl}}` and collection-level Bearer `{{apiKey}}` (left empty), add the docs link in the description, turn off the optional query filters, and replace the faker-filled 2xx example bodies with realistic ones.
