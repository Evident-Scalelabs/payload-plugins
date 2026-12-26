# Evident Payload 4 SEO compatibility trial

Based on FocusReactive `main` at `b645ef0c84` (19 October 2026). This fork evaluates **SEO only** for Cedar Valley. Other packages retain their upstream configuration and are not certified for Payload 4.

The tested host is Payload / `@payloadcms/*` **4.0.0-beta.2**, Next **16.4.0**, React **19.3.0**, Lucide **1.56.0**, Node **24.15.0**. The peer range admits this exact Payload beta; beta.5, beta.6, beta.11, beta.12 and beta.13 are also admitted after the verification below; other betas need their own test.

## Maintained changes

- Admit the tested Payload beta, Next 16 and Lucide 1 in SEO peer dependencies and workspace lock metadata. Keep upstream's v3 development stack and semantic-release version unchanged.
- Use a native accessible toolbar button. Payload 4 removed the old `Button` style, size and icon options; the existing label, icon, CSS and drawer action remain.
- Allow an optional `resolveTitle(values)` property on the existing content extractor. Hosts can share their rendered title calculation with unsaved-form analysis without storing synthetic fields. Existing extractors retain their behavior.
- Strip a leading slash from the configured slug before analysis/preview. Cedar stores full local paths, which otherwise produce `https://site//path` in search previews.

The analysis engine, scoring rules, collections, endpoints and publication behavior are unchanged. Cedar owns its content extractor. Do not move Cedar-specific schema or rendering logic into this fork.

## Build a pinned package

From the repository root, using the actual Node 24.22.3+ executable and Bun:

```sh
node packages/payload-plugin-seo/scripts/pack-payload4.mjs /absolute/output/directory
```

The helper stages only SEO in a temporary directory, pins its build dependencies to the tested host, includes the upstream license, builds JavaScript/CSS/declarations and packs `1.10.1-evident.payload4.7` (beta.13; the script holds the current pins and suffix). It prints the staging directory so `bun run test` can run there. The suffix is applied only to the staged package; upstream source versions remain semantic-release-owned. It does not publish to npm or run the monorepo release workflow.

Publish the resulting tarball as an experimental GitHub release on the Evident fork, tagged at the exact source commit. Cedar pins the release asset URL; its npm lockfile records the tarball integrity. A raw GitHub dependency points at the monorepo root and does not provide this built subpackage.

## Verification and known upstream failures

- Patched SEO builds JavaScript, isolated CSS and TypeScript declarations against both Payload 3.90.1 and 4.0.0-beta.2.
- Stock Payload 3 passes **357/362 tests**; patched Payload 4 passes **358/363**, including the new unsaved-title regression test, with the same five failures: ScoreBadge color class, keyphrase-density detail, zero-subheading detail, inclusive-category grouping and description-length gauge bands. No test was deleted or relaxed. Standalone tests need the jsdom/testing-library dependencies normally hoisted from the upstream workspace; the helper supplies them.
- The upstream workspace lock validates with frozen-lockfile mode.
- Cedar's application and browser acceptance are recorded in its `docs/FOCUSREACTIVE_SEO.md`. A package build alone is not editor/runtime acceptance.

## Taking upstream updates

Keep `upstream` pointed at `https://github.com/focusreactive/payload-plugins.git`. Fetch and merge upstream into the task-owned compatibility branch, reviewing the small runtime changes above. Rebuild the tarball, compare the stock/patched tests, and verify [Cedar’s SEO editor](https://github.com/Evident-Scalelabs/wayfinder-test-site/blob/main/docs/FOCUSREACTIVE_SEO.md#integration) with the new asset on a local copy before changing the pin. Check that unsaved title edits reach the preview without a page write. Create a new release tag and asset for every accepted build; do not replace an existing pinned tarball.

## Beta.5 compatibility — 2026-10-28

Payload and all build-time `@payloadcms/*` packages are pinned to **4.0.0-beta.5** with Node **24.22.1**, Next **16.4.0** and React **19.3.0**. The published peer ranges retain beta.2 and additionally admit only beta.5. The workspace development stack remains on Payload 3.

JavaScript, CSS and declarations build successfully. Tests pass **358/363** with the same five upstream failures listed above; no test was changed or relaxed. The frozen workspace lock validates. The new immutable artifact is `1.10.1-evident.payload4.3`; consumer editor, API and renderer acceptance belongs to each site upgrade.

## Beta.6 compatibility — 2026-11-04

Payload and all staged build-time `@payloadcms/*` packages are pinned to **4.0.0-beta.6**, with Node **24.22.1**, Bun **1.3.9**, Next **16.4.0** and React **19.3.0**. Peer ranges additionally admit only beta.6 while retaining v3, beta.2 and beta.5. The upstream workspace remains on Payload 3. This release changes compatibility/build metadata only; the plugin runtime is unchanged.

JavaScript, isolated CSS and declarations build successfully. Native beta.6 tests pass **358/363** with the same five existing failures listed above; a fresh beta.5 rebuild/test reproduces the identical five failures and counts. The frozen upstream workspace lock validates with no package-resolution changes. The new immutable artifact is `1.10.1-evident.payload4.4`; each site's real editor, API and renderer acceptance remains a consumer responsibility.

## Beta.11 compatibility — 2026-11-23

Payload and all staged build-time `@payloadcms/*` packages are pinned to **4.0.0-beta.11**, with Node **24.22.3**, Bun **1.2.21**, Next **16.4.6** and React **19.3.1**, the minimums beta.11 declares. Peer ranges additionally admit beta.11 while retaining v3, beta.2, beta.5 and beta.6.

Beta.8 renamed `reduceFieldsToValues` to `getDataFromFormState` ([payloadcms/payload#19425](https://github.com/payloadcms/payload/pull/19425)). `src/utils/form-state-values.ts` picks whichever name the installed Payload exports, so one source still builds against the workspace's Payload 3 and against beta.11. The two unsaved-document readers (`useLiveDocument`, `useGenerate`) use it; arguments and results are unchanged.

JavaScript, isolated CSS and declarations build successfully. Native beta.11 tests pass **358/363** with the same five existing failures listed above. The new immutable artifact is `1.10.1-evident.payload4.5`. Cedar's `verify:seo` passed against it: unsaved title preview, all six tabs, no page writes, and modal focus at 1440/390/320px.

## Beta.12 compatibility

The standalone build produces `1.10.1-evident.payload4.6` with Payload and UI 4.0.0-beta.12, Next 16.4.6 and React 19.3.1 on Node 24.22.3. The plugin admits the exact new beta alongside its previous peers. 358 of 363 SEO tests passed. The five failures match the documented beta.11 baseline (badge styling, keyphrase density, empty subheadings, inclusive grouping and description-length bands).

## Beta.13 compatibility — 2026-12-10

The standalone build produces `1.10.1-evident.payload4.7` with Payload and UI 4.0.0-beta.13, Next 16.5.1 and React 19.3.1 on Node 24.22.3. The plugin admits the exact new beta alongside its previous peers. 358 of 363 SEO tests passed, with the same five baseline failures as beta.11 and beta.12. Beta.13's one breaking change (an `interfaceName` collision now fails `generate:types`) does not touch this plugin, which adds no fields.
