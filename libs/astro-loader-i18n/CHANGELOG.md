# astro-loader-i18n

## 1.1.1

### Patch Changes

- 406697c: Fix pruning so it preserves non-plain objects

## 1.1.0

### Minor Changes

- a50e1c8: Add `i18nReference` to reference translated entries without spelling out the locale

### Patch Changes

- 96da145: Upgrade dependencies

## 1.0.2

### Patch Changes

- 8edc646: Fix a bug in the prepublish script.

## 1.0.1

### Patch Changes

- 2d9b32c: Upgrade all dependencies.

## 1.0.0

### Major Changes

- 45ad31a: Include Astro v7 support

## 0.12.0

### Minor Changes

- fe93c0e: Upgrade to Typescript 6; Distribute as non-minified

### Patch Changes

- 893e69e: Upgrade dependencies

## 0.11.1

### Patch Changes

- be16522: Upgrade to Vite 8

## 0.11.0

### Minor Changes

- 5939399: Add compatibility with Astro 6

## 0.10.12

### Patch Changes

- b6a4b5a: Upgrade dependencies

## 0.10.11

### Patch Changes

- 489751e: Adjust publication workflow

## 0.10.10

### Patch Changes

- a600287: Upgrade dependencies

## 0.10.9

### Patch Changes

- 11229b5: Upgrade dependencies
- fbe39e4: Fix content loader asset handling

## 0.10.8

### Patch Changes

- f6a3129: Remove npm token

## 0.10.7

### Patch Changes

- 60d759c: Fix publication

## 0.10.6

### Patch Changes

- 23ca11d: Fix npm publication

## 0.10.5

### Patch Changes

- fc5c7dd: Add workflow call permissions

## 0.10.4

### Patch Changes

- 61fcdd0: Fix npm publication

## 0.10.3

### Patch Changes

- d22d179: Override npm token

## 0.10.2

### Patch Changes

- dae4485: Fix npm publication

## 0.10.1

### Patch Changes

- cfc76ef: Switch to OIDC provenance publication

## 0.10.0

### Minor Changes

- fd1f6ee: Fix hot reload issue for file and content loader

### Patch Changes

- cd8d776: Upgrade dependencies
- 442af4e: Consolidate vitest configuration

## 0.9.1

### Patch Changes

- 8b3d4f9: Revert non-param replacement

## 0.9.0

### Minor Changes

- 414a64a: Replace non-params with segments when buildPath

## 0.8.1

### Patch Changes

- 651a9e0: Support objects nested in arrays in i18n content

## 0.8.0

### Minor Changes

- 8a33e03: Add i18n file loader

## 0.7.9

### Patch Changes

- 42e7515: Fix resolvePath typing

## 0.7.8

### Patch Changes

- 611f6ac: Upgrade dependencies
- bd183ef: Upgrade dependencies

## 0.7.7

### Patch Changes

- 7bd69e1: Improve parse locale heuristic

## 0.7.6

### Patch Changes

- 8960dba: Fix homepage path

## 0.7.5

### Patch Changes

- 65e4dfc: Upgrade dependencies
- 385f153: Refactor project

## 0.7.4

### Patch Changes

- 63cb021: Upgrade dependencies

## 0.7.3

### Patch Changes

- 394c0cd: Upgrade dependencies

## 0.7.2

### Patch Changes

- b714569: Upgrade dependencies
- 275f508: Process object in arrays with i18n content loader

## 0.7.1

### Patch Changes

- 2f47d28: Add i18nProps helper

## 0.7.0

### Minor Changes

- eb5d972: feat: make segment generation per entry possible

  **This is a breaking change.** Add a `generateSegments` attribute to your `i18nPropsAndParams` configuration. See README.md for more details.

## 0.6.6

### Patch Changes

- 7bed19e: Add `prefixDefaultLocale` option to `i18nPropsAndParams` (thank you @duy-the-developer)

## 0.6.5

### Patch Changes

- 502ccc1: Enhance base path handling
- bcaf1d8: Document public exports

## 0.6.4

### Patch Changes

- 1ca5343: Prune slashes in `resolvePath`

## 0.6.3

### Patch Changes

- 3172f8c: Export resolvePath helper function

## 0.6.2

### Patch Changes

- 3b168c5: Append base_url to paths

## 0.6.1

### Patch Changes

- d5e5e5e: Produce absolute paths as Astro also does

## 0.6.0

### Minor Changes

- cd37b7e: Make all paths relative

## 0.5.2

### Patch Changes

- 16caf12: Fix prune locales in nested arrays

## 0.5.1

### Patch Changes

- 3714427: Resolve contentPath for index files

## 0.5.0

### Minor Changes

- 2d99af3: Add contentPath to entries data

### Patch Changes

- 799480d: Add undefined locale for unrecognized content

## 0.4.0

### Minor Changes

- 302ee2f: Add i18n content loader

### Patch Changes

- bfc9d46: Upgrade dependencies

## 0.3.1

### Patch Changes

- 8f8ecf5: Improve `extendI18nLoaderSchema` return type

## 0.3.0

### Minor Changes

- 47e73bd: Add `translatedPath` to props

## 0.2.7

### Patch Changes

- fdd471b: Fix error in parsing of locales from paths

## 0.2.6

### Patch Changes

- c304593: Enhance parseData inside i18nLoader

## 0.2.5

### Patch Changes

- f8c74ef: Simplify parseDataProxy

## 0.2.4

### Patch Changes

- bd303c5: Add source maps

## 0.2.3

### Patch Changes

- bc5c8ea: Enhance error messages
- 38134d0: Improve translation id generation

## 0.2.2

### Patch Changes

- 21d4dad: Enhance type packaging

## 0.2.1

### Patch Changes

- 6056aaa: Export extendI18nLoaderSchema as localizedSchema
- b0cc973: Upgrade dependencies

## 0.2.0

### Minor Changes

- aa75291: Enhance README.md
- e406dbb: Improve `i18nPropsAndParams` type-safety

### Patch Changes

- bc18996: Add getStaticPaths helpers

## 0.1.0

### Minor Changes

- b745ea0: Add i18n loader and schemas

## 0.0.5

### Patch Changes

- c9ffa98: Distribute LICENSE and README.md

## 0.0.4

### Patch Changes

- dc7abbd: Add release management scripts

## 0.0.3

### Patch Changes

- 708b192: Fix release management

## 0.0.2

### Patch Changes

- 3c5f233: Add release management
