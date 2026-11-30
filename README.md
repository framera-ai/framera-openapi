# Framera OpenAPI

The OpenAPI 3.1 description of the [Framera API](https://developer.framera.ai/docs), plus a ready-made Postman collection.

[![Run in Postman](https://run.pstmn.io/button.svg)](https://www.postman.com/framera-ai-8225569/framera-ai/collection/60662239-1d27c93f-f556-44f2-b090-8126cdaba95e)

Finished AI films, talking avatars, UGC ads, images, audio and swaps from one API. Highest quality, lowest price. You pay per request from a prepaid balance; `GET /v1/models` and `POST /v1/quotes` give live prices.

## Files

| File | What it is |
| --- | --- |
| [`openapi.yaml`](openapi.yaml) | The spec (OpenAPI 3.1) |
| [`openapi.json`](openapi.json) | The same spec as JSON |
| [`postman/framera-api.postman_collection.json`](postman/framera-api.postman_collection.json) | Postman collection, one folder per product |
| [`postman/framera.postman_environment.json`](postman/framera.postman_environment.json) | Postman environment with `baseUrl` and `apiKey` |

Raw URLs, for tools that import from a link:

```
https://raw.githubusercontent.com/framera-ai/framera-openapi/main/openapi.yaml
https://raw.githubusercontent.com/framera-ai/framera-openapi/main/openapi.json
```

## Authentication

Every request needs your API key from the [developer console](https://developer.framera.ai):

```
Authorization: Bearer fr_live_…
```

Keep keys on your server. Every request is real and paid from your balance, so price it first with `POST /v1/quotes`.

## Import

**Postman.** Open the public collection with the **Run in Postman** button above ([Framera AI on Postman](https://www.postman.com/framera-ai-8225569/framera-ai/collection/60662239-1d27c93f-f556-44f2-b090-8126cdaba95e)) and fork it, or import `postman/framera-api.postman_collection.json` and `postman/framera.postman_environment.json`, pick the "Framera API" environment, and paste your key into `apiKey`. You can also import `openapi.yaml` (or its raw URL) directly.

**Insomnia.** Create > Import, then choose `openapi.yaml` or paste the raw URL. Set the Bearer token on the collection to your key.

**Bruno.** Collection > Import Collection > OpenAPI V3 Spec, then choose `openapi.yaml`. Set the Bearer token to your key.

## Generate a client

With [OpenAPI Generator](https://openapi-generator.tech):

```bash
npx @openapitools/openapi-generator-cli generate \
  -i https://raw.githubusercontent.com/framera-ai/framera-openapi/main/openapi.yaml \
  -g typescript-fetch \
  -o ./framera-client
```

Swap `-g typescript-fetch` for any generator, such as `python`, `go`, `java`, `csharp`, `php` or `ruby`.

For Node and Python there are official SDKs, with upload helpers, waiting for jobs, retries and webhook checks built in:

- Node: [`@framera/sdk`](https://www.npmjs.com/package/@framera/sdk) (`npm install @framera/sdk`)
- Python: [`framera`](https://pypi.org/project/framera/) (`pip install framera`)

## Docs

- Guides and reference: https://developer.framera.ai/docs
- Console (keys, balance, webhooks): https://developer.framera.ai

## License

The spec files and the Postman collection are under the [MIT License](LICENSE).
