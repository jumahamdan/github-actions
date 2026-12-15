# Deploy · Web hosting

Runs a configured website or application deployment/promotion through the supported Cloudflare, Vercel or Netlify adapter.

## When to use it

Use it for the provider actually hosting that product, after its candidate and destination have been approved. This reusable workflow runs only when a product caller invokes it.

## What it produces

A deployment receipt identifying the candidate, provider, target and result.

## Setup and limits

Each provider receives only its explicitly named existing token. Review any provider-side automatic deployment triggers to avoid duplicate or ungated deployment. A successful provider operation still needs the product’s deployed health checks; the web-delivery caller can add them with `health: true`. For Cloudflare/OpenNext, deploy the single bundled Worker file (not `.open-next/worker.js`), and use named staging and production Wrangler environments. Production is a second deployment of the same retained candidate, decided by the product owner; `promote` is rollback within one Worker. See the [Cloudflare flow](../deployment.md#cloudflare-staging-check-production).

## Adopting it for Cloudflare

The staging, health check, release and rollback chain has run end to end on a real product. Before the first run: make `develop` the repository's default branch (GitHub only starts manual workflows whose file is on the default branch), bring the workflows and configuration to `main` before the first release, and expect the first release's health check to fail until the domain is attached to the new Worker. The [deployment guide](../deployment.md#adopting-it-in-a-product-what-the-first-real-run-needs) lists every step and the exact rollback input.

## Details

- [Configuration and operating guide](../deployment.md)
- [Exact inputs, outputs and secret names](../workflow-contracts.md#v2-web-deploy)
- [Workflow source](../../.github/workflows/v2-web-deploy.yml)
- [All workflows](Workflow-index.md)
