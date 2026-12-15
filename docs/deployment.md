# Cloud deployment, health, and WordPress contracts

These modules execute supported provider commands against explicitly named targets. Contract tests use synthetic responses; no account has been deployed, credentials created, or provider integration certified by the library tests. Consumer adoption must validate the account's permissions and a staging deployment separately.

Run `python3 -m shared_ci.deploy --root /checkout --config .ci/deploy.json`, `python3 -m shared_ci.health --root /checkout --config .ci/health.json`, or `python3 -m shared_ci.wordpress --root /checkout --config .ci/wordpress.json`. Python 3.11 or newer is required. Successful receipts use `schema: 1` and `status: passed`; WordPress additionally says `packaged_not_published`.

## Workflow and candidate contract

Deployment configuration declares `provider`, `operation`, `environment`, exact `allowed_refs` such as `refs/heads/staging`, `inputs`, `tools`, `settings`, and optional `working_directory`, `timeout`, and `receipt`. Paths are relative to the checkout root unless explicitly described below. Unknown fields fail. Each CLI tool uses a nonempty argument-array `command`, exact `version`, and optional `version_arguments` (default `--version`). Install the pinned tools and their dependencies before giving the job credentials. Tool installation is a separate workflow concern; example versions are illustrative contract pins, not an instruction to upgrade consumers blindly.

The caller first authenticates the originating successful run and imports its retained candidate. It then passes `candidate`, `expected_identity`, and `expected_source_sha` as runtime arguments to `deploy.execute`, with `require_candidate=True` for every mutation, including `promote`. These values come from authenticated transport and the approved release selection; future build digests do not belong in committed configuration. The module verifies the manifest, every recorded file/check, current security gates, and the clean matching Git tree. Every expanded deployment input must appear in the candidate's input/artifact inventory with its actual SHA-256 and size. The receipt records the selected candidate identity and the digest derived from those verified files. Missing, additional, or altered deployment files fail before any provider call.

The CLI exposes `--candidate`, `--expected-identity`, `--expected-source-sha`, and `--require-candidate`; the workflow supplies their runtime equivalents after import. For standalone validation/emulator/snapshot fixtures, the older `expected_input_digest` remains available and is the SHA-256 of sorted compact JSON mapping relative names to file SHA-256 values. Such receipts explicitly say `input_authentication: declared_digest`; they cannot satisfy an authenticated provider promotion. A configured digest cannot bypass `require_candidate=True`. If supplied alongside a retained candidate, it must agree with the derived digest. Include every source/configuration/lockfile that can affect a source build and all files in each prebuilt output. Keep credentials, `.git`, caches, generated receipts, and provider-mutated state out of these input selections. Output/config files consumed by an adapter must belong to the selected inputs; changes to candidate files during execution fail. Deployment receipts cannot overwrite candidate files, check receipts, or the manifest.

Credentialed jobs require GitHub Actions `push` or `workflow_dispatch` on an allowed branch and `DEPLOYMENT_ENVIRONMENT` equal to the declared GitHub environment. The caller must declare that environment, apply its protection policy, and serialize deployments by provider/project/environment. Pull requests and forks never receive publishing credentials. Serialize baseline snapshots with deployment as well. Artifact retention and the evidence manifest connect the module receipt to repository, source, originating run, and release identity; a successful command receipt alone is not promotion authority.

Each command receives only its provider's declared credentials and an isolated temporary HOME/XDG configuration directory. Existing developer CLI logins are not used. Temporary derived access tokens are registered for redaction. Secrets never appear in the JSON examples or command arguments. Provider responses stay in memory; receipts contain identities/fingerprints, not raw configuration or response bodies. Ensure a project's trusted deployment hooks also avoid logging secrets.

| Provider | Explicit credentials and variables | Tools | Result identity |
| --- | --- | --- | --- |
| AWS | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` from the workflow's OIDC role; account/region in JSON | AWS CLI, CDK for stacks | Stack/change-set identity or bucket/artifact/invalidation identity |
| Firebase | `GOOGLE_APPLICATION_CREDENTIALS` pointing outside source/artifacts to workflow-generated ADC credentials; project in JSON | Firebase CLI; Google SDK for function/index verification or access tokens | Function revision, live Hosting release, ruleset, index/field identity |
| Cloudflare | `CLOUDFLARE_API_TOKEN`; account and worker in JSON | Wrangler | Version and active deployment identity |
| Vercel | `VERCEL_TOKEN`; organization/project/target in JSON and matching `.vercel/project.json` | Vercel CLI with environment token support | REST-verified project/deployment identity |
| Netlify | `NETLIFY_AUTH_TOKEN`; site UUID/context/production in JSON | Netlify CLI | Site/deploy identity plus artifact fingerprint |
| Firebase emulators | None; `demo-` project only | Firebase CLI, Java where required, pinned project test runtime | Fresh report with executed passing tests |
| WordPress package | None | Exact pinned PHP when PHP files are selected | Deterministic ZIP SHA-256 and selected-file hashes |

No adapter creates keys, provisions IAM/service accounts, changes GitHub rules, or selects a production promotion automatically. AWS identity must be a temporary assumed role in the configured account. Google SDK receives the exact same ADC path as Firebase. Provider credentials should have only the selected component's required permissions; e.g. rules or Hosting jobs need no Functions deployment grant.

## AWS CDK and static files

[CDK example](../examples/deploy-aws-cdk.json) supports `validate` (synth and read-only template diff) and `deploy`. Both verify AWS account/region and synthesized stack identity. Deployment prepares a CloudFormation change set, inspects its structured operations, then executes that named change set. Removal/replacement of DynamoDB tables, S3 buckets, Cognito pools, KMS keys, and RDS instances/clusters is rejected. Additional `protected_types` extend that set; `protected_logical_ids` reject any operation on selected resources. Unresolved dynamic operations, pagination, and nested stack changes fail closed because their complete effects have not been inspected. A consumer with nested stacks needs a dedicated nested-change-set contract before adoption. Non-replacement modifications still require product review; this is not a universal data-migration proof.

`externally_managed_ssm_parameters` is an explicit list, including an empty list when none exist. The helper reads parameter metadata versions without reading values, rejects synthesized ownership of those names, and verifies versions remain unchanged after deployment. This preserves runtime model/cap overrides separately from deployment defaults. Declare every override the product owns at runtime; this cannot discover undisclosed dashboard settings. Product quota assertions belong in the product tests. CDK bootstrap resources, context lookups, immutable dependency installs, IAM scopes, and approvals remain caller setup.

The [static-site example](../examples/deploy-aws-static.json) requires a prebuilt directory, expected S3 owner, and a CloudFront distribution in the same account referencing that bucket. It runs `s3 sync` with no symlink following, then creates an invalidation and waits for it. Obsolete object deletion requires explicit `delete_obsolete: true`. The receipt records an artifact fingerprint and invalidation ID. This operation is an in-place sync, so readers may see intermediate files; consumers needing atomic switching should use versioned prefixes and a separately reviewed distribution switch. Successful upload/invalidation is followed by application health checks; it is not a full remote byte-by-byte audit.

## Firebase

Separate [Functions](../examples/deploy-firebase-functions.json), [Hosting](../examples/deploy-firebase-hosting.json), [rules](../examples/deploy-firebase-rules.json), and [indexes](../examples/deploy-firebase-indexes.json) contracts allow independent deployment. `components` becomes an explicit CLI `--only` list; nothing silently deploys the whole project. `config` names the real `firebase.json`; source/public/rules/index files must be candidate-bound. Paths inside that provider configuration resolve from its directory.

Functions require `allow_provider_rebuild: true` because Firebase builds their source again. List every expected Gen 2 function name and region; each must expose an ACTIVE revision after deployment. The receipt labels this `same_source_provider_rebuild`. Gen 1 functions need an explicit adapter extension before adoption. Hosting accepts prebuilt `public` output; framework `source` builds and Hosting predeploy hooks are rejected. The configured live channel must have a FINALIZED release; preview releases do not satisfy verification. Hosting/function identities are observed after a serialized operation, not cryptographic assertions about provider build internals.

Rules require release-to-source mappings (`cloud.firestore` or named database, and `firebase.storage/<bucket>`). The active ruleset must belong to the exact project and its source bytes must match the selected file. Index verification compares declared composite fields/query scope and demands READY. Field overrides compare index configuration and optional TTL state through `gcloud firestore indexes fields describe`. Index creation/TTL activation can take longer than deployment; a not-ready result blocks release and must be reverified once the provider finishes. The adapter does not silently treat a pending index as success. Extra remote indexes and removal of obsolete indexes are governed by Firebase's noninteractive deployment semantics; this module verifies requested entries rather than promising destructive synchronization.

[Emulator example](../examples/deploy-firebase-emulators.json) uses operation `emulate`, environment `test`, a `demo-` project, configured emulator ports, and a real `test_command`. Port 3000 is forbidden. `emulators:exec` is the CLI's documented script-string interface, so the validated argument array is encoded with POSIX argument quoting. A prior report is removed; absent, empty, skipped-only, failed, or malformed JUnit/Flutter evidence fails. The caller installs locked test dependencies, Java and emulator binaries ahead of time, and configures nonconflicting ports. No provider credentials are passed to emulator processes.

## Cloudflare, Vercel, and Netlify

The [Cloudflare/OpenNext example](../examples/deploy-cloudflare-opennext.json) deploys one self-contained, already bundled Worker file with `--no-bundle`. Explicit Wrangler environment/account/worker values must agree, and custom Wrangler `build.command` values are rejected. `settings.wrangler_environment` is required and must exist under `env` in the Wrangler configuration, so staging and production must both be named Wrangler environments; a top-level-only production configuration is refused.

Do not point `entrypoint` at `.open-next/worker.js`. That file is a small stub that imports `./cloudflare/*.js`, `./middleware/handler.mjs` and `./server-functions/default/handler.mjs`. `--no-bundle` does not follow those imports, so only the stub would be uploaded and the Worker would be broken. Bundle once, in the validated build job, using the staging Wrangler environment:

```sh
opennextjs-cloudflare build
wrangler deploy --dry-run --outdir .worker-bundle --env staging
```

The dry run uploads nothing. It writes one self-contained `.worker-bundle/worker.js` (with its source map and a README), including any Durable Object classes exported by a custom `main`. Set `artifact_directory` to `.worker-bundle` and `entrypoint` to `.worker-bundle/worker.js`. List in `inputs` the Wrangler configuration, `.worker-bundle`, and the static assets directory named by the configuration's `assets.directory` (`.open-next/assets` for OpenNext); the configured assets directory must be among the selected inputs. Build-time values baked into the bundle, such as Wrangler `define`, are fixed when the bundle is created, so they must not differ between staging and production if the same retained bytes are deployed to both.

The deployed version is read from the `Current Version ID:` line that Wrangler prints, so the pinned Wrangler `version` in the configuration matters; change it only after confirming that output. Only `CLOUDFLARE_API_TOKEN` is passed to Wrangler. R2 is only a binding in the product's own Wrangler configuration; the adapter performs no R2 object operations. Changes to bindings/migrations remain visible provider configuration and need normal review.

Authenticated `promote` selects an existing version from the prior deployment receipt and deploys it at 100%; both operations verify the active deployment's version identity. That version must belong to the same account and worker, so `promote` is the rollback path inside one Worker. It does not move a build from a staging Worker to a separate production Worker; that is a second `deploy` of the same retained candidate files using a production deploy configuration (see below).

### Cloudflare: staging, check, production

1. Build one candidate on `staging`: OpenNext build, `wrangler deploy --dry-run --outdir .worker-bundle --env staging`, then retain it through the candidate configuration.
2. Deploy it to the staging Worker with [`deploy-cloudflare-opennext.json`](../examples/deploy-cloudflare-opennext.json).
3. Check the deployed staging site with a [health configuration](../examples/deploy-health.json). The `web-delivery` caller adds this as a `health` job when `health: true` (default config `.ci/health-staging.json`).
4. On `main`, release the same retained candidate to the production Worker with [`deploy-cloudflare-production.json`](../examples/deploy-cloudflare-production.json) (production Wrangler environment and Worker), then check the live site (default `.ci/health-production.json`).
5. To roll back, run `promote` with [`deploy-cloudflare-promote.json`](../examples/deploy-cloudflare-promote.json) against an earlier verified version in the same Worker.

The release is a manual decision by the product owner. It is not mechanically bound to the staging health receipt: a green staging check informs that decision but does not authorize or trigger it. The [Cloudflare caller selection](../templates/callers/cloudflare.json) renders this staging and release pair.

#### Adopting it in a product: what the first real run needs

This chain has run end to end on a real product (staging deploy, health, release, rollback). These points were not obvious until then:

- **Default branch.** GitHub starts a manual workflow only if its file exists on the repository's default branch. Make `develop` the default, or the staging workflows cannot be started before anything reaches `main`. `--ref` only chooses which branch's copy runs.
- **Release needs `main`.** `release.yml` and `rollback.yml` run only from `main`, so the caller workflows and `.ci/` configuration must reach `main` (pull request from `staging`) before the first release. The candidate is still the one built on `staging`.
- **Secret scanner.** The `ci` and `promotion-checks` recipes need a `binary_manifest` that installs the pinned Gitleaks binary when `.ci/security.json` scans with it; otherwise the security job fails with `Cannot start command: gitleaks`.
- **Token.** One repository-level `CLOUDFLARE_API_TOKEN` limited to the product's account with Workers Scripts edit was enough to deploy a Worker with static assets, KV, a rate limit and a Durable Object binding, and to create the production Worker on first release.
- **First release.** The first production deploy creates the Worker; nothing serves it yet. Set Worker secrets, then attach the domain. The release's health job fails until the domain points at the Worker; attach it and re-run the failed jobs. Worker secrets, KV content and domains are outside this workflow.
- **Health checks behind Cloudflare.** Checks send `User-Agent: shared-ci-health/1`; Browser Integrity Check rejects the default Python agent.
- **Rollback input.** `rollback.yml` takes the same `candidate` JSON the release used and a `prior_deployment` selector for the release run to return to:

  ```json
  {
    "repository": "owner/product",
    "run_id": "123",
    "run_attempt": 1,
    "artifact_name": "delivery-run-123-attempt-1",
    "run_head_sha": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "expected_workflow": ".github/workflows/release.yml",
    "allowed_branches": ["main"],
    "allowed_events": ["workflow_dispatch"]
  }
  ```

  `run_attempt` is a number; a quoted value is refused. Rollback restores the Worker version only, not secrets, KV content or other state.
- **Plain deploys.** Leave `prior_deployment` at its default for a normal deploy; it is only for `promote`.

The [Vercel example](../examples/deploy-vercel-prebuilt.json) uses `.vercel/output` produced by the pinned project build and `--prebuilt --archive=tgz`. Preserve the Build Output API files, project linkage and intended build environment together. `build_mode: source` instead requires `allow_rebuild: true` and records `provider_rebuild`. Authenticated `promote` obtains the immutable deployment URL and ID from the prior successful receipt, checks the same organization/project, and only targets production. Deployment identity is checked through Vercel's authenticated v13 deployment API before and after promotion; no unsupported `inspect --json` flag is assumed. READY and the exact recorded ID are mandatory. Provider previews/protection and custom environment policy remain project configuration.

Both provider promotions receive `promotion_receipt` as an `AuthenticatedReceipt` returned by `evidence.fetch_receipt`. Plain JSON is refused, and the authenticated object's integrity is rechecked before using it. The receipt must identify the selected retained candidate/source, provider, account/project/worker, and expected source environment. Its authenticated producer must be a push/manual run on `promotion_source_refs`, which defaults to `allowed_refs`; PR evidence cannot authorize promotion. Committed `promotion_source_environment` defaults to the current environment; set it to `staging` and `promotion_source_refs` to `["refs/heads/staging"]` for a staging-to-production Vercel promotion. The destination still must match the job's protected `DEPLOYMENT_ENVIRONMENT` and current allowed branch. Leave future `settings.version_id`/`settings.deployment_url` out of committed configuration; if present, they must exactly equal authenticated runtime selection. The new receipt retains the prior receipt's canonical fingerprint and authenticated run/artifact provenance. The standalone CLI does not accept a raw prior-receipt file as authentication; provider promotion uses the wrapper/API with authenticated transport.

The [Cloudflare promotion example](../examples/deploy-cloudflare-promote.json) keeps the same staging worker and supports switching back to a previously verified version there. The [Vercel promotion example](../examples/deploy-vercel-promote.json) runs on `main` in the production environment and selects the same project's earlier staging deployment. Both omit runtime-generated provider identities from the committed files.

The [Netlify example](../examples/deploy-netlify-prebuilt.json) uses explicit site UUID, context, production boolean and built directory. Prebuilt deployment always passes `--no-build` because modern CLI deploy otherwise builds. `build_mode: source` with `allow_rebuild: true` runs the pinned local build first, then deploys its output without a second build; its receipt says `local_rebuild`. Product build source and lockfiles must be part of the selected candidate. Netlify Functions/Edge Functions generated through that build require the consumer's normal Netlify build configuration; the shared contract does not invent a separate serverless bundle.

## Configuration drift and product checks

[Snapshot example](../examples/deploy-config-snapshot.json) executes a real read-only Firebase Remote Config fetch. AWS CDK provider supports `kind: ssm-metadata` and `kind: alarms` with explicit account/region. Operation `snapshot` fingerprints returned JSON and retains no raw settings. Adding `baseline` pointing to the prior receipt makes drift a failure. This is a redacted fingerprint comparison, not a field-level diff or automatic reconciliation. Provider response ordering/metadata may change the fingerprint; review the provider configuration before replacing the approved baseline. SSM snapshots include parameter metadata, not secret values.

The [runtime-test example](../examples/deploy-runtime-checks.json) invokes the existing quality runner against real consumer-owned pytest tests and requires fresh JUnit evidence. Consumers define their actual contract: Cognito authorization/claims, SQS/Firehose delivery and retry behavior, API Gateway responses, DynamoDB persistence, SES/SNS routing, scheduled-job idempotency, and Bedrock model/cap behavior as applicable. The generic example does not create those tests or claim they passed. Mock/service-fixture tests run without credentials. Paid/live Bedrock evaluation belongs to the separate gated AI module; deployments never implicitly invoke it. Public or authorized private HTTP runtime behavior can use health probes. Credentialed business-level integration tests need a separately scoped consumer job rather than ambient secrets added to the quality runner.

## Exact previous-candidate recovery

Recovery uses an explicitly selected previous candidate through the existing operations; there is no generic `rollback` operation in `deploy.py`. The operator first retrieves and authenticates the prior retained candidate and its successful deployment receipt, checks that the current database/configuration remains compatible, and chooses the same exact environment/account/project. Record the current and target candidate/deployment identities in the release's recovery decision. Never infer the prior version from a moving branch or tag.

Use a clean checkout/output directory containing that prior candidate's recorded files and locks. Supply its runtime manifest path, approved identity and source SHA with `require_candidate=True`, retain the matching library/tool pins, and run the normal adapter with a new unique receipt path. Keep both the prior successful receipt and this recovery receipt linked by their hashes in release evidence; the adapter's returned identity is the observed recovery result, not a claim that an old provider instance was resurrected. Current security gates still apply; authenticated fresh scan evidence can authorize the preserved candidate without rewriting its original identity.

| Provider | Actual recovery call | Important boundary |
| --- | --- | --- |
| AWS CDK | `operation: deploy` using the selected previous source/configuration | Synth/diff/change-set protection runs again. Protected removal/replacement and runtime SSM override changes remain blocked. Compatible code rollback is separate from data restoration. |
| AWS static | `operation: deploy` using the selected previous built directory | Sync and CloudFront invalidation run again. Set obsolete-object deletion only if reviewed; stale files may otherwise remain. It is an in-place publication. |
| Firebase Functions | `operation: deploy`, `components: [functions]`, previous source/locks, `allow_provider_rebuild: true` | Firebase builds that source again. Record the newly observed ACTIVE revision; this is a source redeployment, not byte-identical promotion. |
| Firebase Hosting/rules/indexes | `operation: deploy` with only the chosen prior component files | Verify live release/rules bytes/index readiness again. Reverting rules may reintroduce access defects; reverting index configuration does not restore data. |
| Cloudflare | `operation: promote` with authenticated prior deployment evidence and unchanged explicit worker/environment | Require the receipt's selected version at 100% in the resulting active deployment. Review binding/schema compatibility before the switch. |
| Vercel | `operation: promote`, `target: production`, authenticated prior deployment evidence | Project/organization/READY and exact deployment ID must match. Promotion does not restore external database or runtime secrets. |
| Netlify | `operation: deploy`, `build_mode: prebuilt`, previous built directory and exact site/context | Creates a new deploy ID from retained output, with `--no-build`; the helper does not call an unimplemented provider restore endpoint. Source mode is an explicit rebuilt recovery instead. |

After the command, run the same configured HTTP/body/header/association, DNS/TLS and product compatibility checks against the recovered target. Link their new receipts to the observed deployment identity and the previous candidate's immutable artifact hashes. A failed recovery or missing health proof remains failed; do not mark it complete merely because the provider accepted an upload. Backup/restore, irreversible migrations, external notification side effects and runtime-secret restoration follow the separately owned product recovery procedure.

## Health verification

[Health example](../examples/deploy-health.json) performs real HTTP GET assertions, DNS resolution and TLS chain/hostname/expiry checks. HTTP supports expected status list, exact response headers, required body fragments and JSON field equality. Every HTTP check sends the fixed `User-Agent: shared-ci-health/1`, because edge protection such as Cloudflare's Browser Integrity Check answers 403 to the default Python agent; a product that filters by agent can allow that value. It refuses redirects, embedded URL credentials, secret-like query parameters and oversized bodies. Optional `header_env` maps an HTTP header to a named existing environment secret; that requires trusted branch context and HTTPS. Bodies and header values are not recorded; receipts retain a response hash, status and host.

DNS can require a subset of IP addresses. TLS uses system trust or a repository-selected `ca_file`, SNI/hostname verification, and configurable minimum remaining lifetime. Private addresses are allowed for an authorized target. Attempts, retry delay, response size and wall-clock duration are bounded, including slow DNS and streaming responses. Check `status`/build JSON against the deployed release when the application exposes identity. Failed or cancelled health evidence cannot establish a successful release.

## WordPress delivery

[Package example](../examples/wordpress-package.json) selects an explicit unique list of regular component files. PHP files receive an exact version check and real `php -l`; HTML fragments require matching explicit tags (optional closing-tag shorthand is deliberately unsupported). This validates syntax/structure, not browser appearance or plugin business behavior. Credentials, `wp-config.php`, environment files, private-key formats and source-control directories are excluded. ZIP contents use sorted names, fixed timestamps/modes and stored bytes for reproducibility. Validation cannot mutate the selected files.

The result is a ZIP/hash and a manual handoff: confirm backup, install through the existing WordPress process, clear cache, verify changed pages/association files, retain evidence and the previous package for rollback. No Hostinger dashboard operation or live WordPress update occurs. Dashboard-only content is outside this package until its separate migration.

## Primary command references

- [AWS CDK deploy methods](https://docs.aws.amazon.com/cdk/v2/guide/ref-cli-cmd-deploy.html)
- [Firebase CLI](https://firebase.google.com/docs/cli) and [emulator execution](https://firebase.google.com/docs/emulator-suite/install_and_configure)
- [Firebase rules management](https://firebase.google.com/docs/rules/manage-deploy)
- [Google SDK field-index inspection](https://cloud.google.com/sdk/gcloud/reference/firestore/indexes/fields/describe)
- [Wrangler Worker/version commands](https://developers.cloudflare.com/workers/wrangler/commands/workers/)
- [Vercel deploy](https://vercel.com/docs/cli/deploy) and [deployment REST lookup](https://vercel.com/docs/rest-api/deployments/get-a-deployment-by-id-or-url)
- [Netlify deploy](https://cli.netlify.com/commands/deploy/)
