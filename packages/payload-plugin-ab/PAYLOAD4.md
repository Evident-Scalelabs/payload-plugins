# Evident Payload 4 A/B compatibility trial

Based on FocusReactive `b645ef0c849e8390f0b0bca91885580e1fc6a36c`, in the same fork as the accepted SEO port. This package is tested on Payload/UI **4.0.0-beta.2**, Next **16.4.0**, React **19.3.0**, Node **24.15.0**. Beta.5, beta.6, beta.11, beta.12, beta.13 and beta.15 are also admitted after the verification below; other betas require another test.

## Maintained delta

- Admit the exact tested Payload/UI beta in peer ranges and matching workspace lock metadata. Keep the upstream v3 development stack and semantic-release version.
- Pass the configured collection, slug and display-name fields into the existing variants panel, so non-default fields work through its duplicate/edit UI.
- Require authentication and a configured collection at the duplicate endpoint. Use the server's slug-field configuration, native write access and request identity. Create variants as drafts so duplication alone does not assign traffic; publishing remains explicit. Preserve native access-error status.

- Continue the request when the selected original path is already the current URL. Rewriting a fresh original assignment to itself re-enters Next 16 proxy and can repeatedly reassign until a variant wins. Preserve the assignment cookies on the continuation response.

The allocation algorithm, cookie selection, manifest format, analytics implementation and statistics remain upstream-owned. No Cedar business schema belongs in this fork.

## Build and verify

With the actual Node 24.22.3+ executable and Bun on PATH:

```sh
node packages/payload-plugin-ab/scripts/pack-payload4.mjs /absolute/output/directory
```

The helper stages only A/B, includes the upstream license, pins the tested host dependencies, builds JS/declarations and packs `2.10.1-evident.payload4.7` (beta.15; the script holds the current pins and suffix). Its suffix changes only the staged manifest; upstream source versions stay semantic-release-owned. It does not publish to npm or run the monorepo release workflow.

Stock v3 and unmodified v4 both build and pass **48/48 tests**. The five new public-plugin/middleware regression checks first fail on stock source, then the patched v3 and v4 builds both pass **53/53**. No tests are deleted or relaxed. The workspace lock validates in frozen mode. Cedar's real editor/renderer, native migrations and browser assignment acceptance are recorded separately in its A/B trial document; a package build alone is insufficient.

## Upstream updates

Fetch `upstream/main` and review the four small source changes above when merging updates into the Evident fork. Rebuild, compare stock/patched tests, then verify [Cedar’s variant assignment and rendering](https://github.com/Evident-Scalelabs/wayfinder-test-site/blob/main/docs/FOCUSREACTIVE_AB.md#reviewing-a-variant) with the built asset on a local copy. Every accepted package gets a new immutable experimental tag/asset, exact source commit and application lock integrity. Never replace an existing pinned tarball. Preserve the existing SEO pin and compatibility patch.

## Beta.5 compatibility — 2026-10-28

Payload and all build-time `@payloadcms/*` packages are pinned to **4.0.0-beta.5** with Node **24.22.1**, Next **16.4.0** and React **19.3.0**. The published peer ranges retain beta.2 and additionally admit only beta.5. The workspace development stack remains on Payload 3.

JavaScript and declarations build successfully; all **53/53** tests pass. The frozen workspace lock validates. The new immutable artifact is `2.10.1-evident.payload4.2`; consumer editor, API and renderer acceptance belongs to each site upgrade.

## Beta.6 compatibility — 2026-11-04

Payload and all staged build-time `@payloadcms/*` packages are pinned to **4.0.0-beta.6**, with Node **24.22.1**, Bun **1.3.9**, Next **16.4.0** and React **19.3.0**. Peer ranges additionally admit only beta.6 while retaining v3, beta.2 and beta.5. The upstream workspace remains on Payload 3. This release changes compatibility/build metadata only; the plugin runtime is unchanged.

JavaScript and declarations build successfully; native beta.6 tests pass **53/53**, matching a fresh beta.5 rebuild/test. The frozen upstream workspace lock validates with no package-resolution changes. The new immutable artifact is `2.10.1-evident.payload4.3`; each site's real editor, API and renderer acceptance remains a consumer responsibility.

## Beta.11 compatibility — 2026-11-23

Payload and all staged build-time `@payloadcms/*` packages are pinned to **4.0.0-beta.11**, with Node **24.22.3**, Bun **1.2.21**, Next **16.4.6** and React **19.3.1**, the minimums beta.11 declares. Peer ranges additionally admit beta.11 while retaining v3, beta.2, beta.5 and beta.6. The plugin runtime is unchanged.

JavaScript and declarations build successfully; native beta.11 tests pass **53/53**. The new immutable artifact is `2.10.1-evident.payload4.4`; Cedar's upgrade carries the consumer acceptance.

## Beta.12 compatibility

The standalone build produces `2.10.1-evident.payload4.5` with Payload and UI 4.0.0-beta.12, Next 16.4.6 and React 19.3.1 on Node 24.22.3. The plugin admits the exact new beta alongside its previous peers. All 53 A/B tests passed.

## Beta.13 compatibility — 2026-12-10

The standalone build produces `2.10.1-evident.payload4.6` with Payload and UI 4.0.0-beta.13, Next 16.5.1 and React 19.3.1 on Node 24.22.3. The plugin admits the exact new beta alongside its previous peers. All 53 A/B tests passed.

## Beta.15 compatibility — 2026-12-29

The standalone build produces `2.10.1-evident.payload4.7` with Payload and UI 4.0.0-beta.15, Next 16.5.3 and React 19.3.1 on Node 24.22.3. The plugin admits the exact new beta alongside its previous peers; beta.14 was not tested. All 53 A/B tests passed. The SEO package has no beta.15 build: Cedar replaced it with its own search preview, and other sites stay on their pinned release.
