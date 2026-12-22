# @collana-solutions/eslint-config

## 4.0.0

### Major Changes

- [#25](https://github.com/collana-solutions/eslint-config/pull/25) [`d6aaa97`](https://github.com/collana-solutions/eslint-config/commit/d6aaa974c615329651a8882d023b64e8be40769b) Thanks [@neotob](https://github.com/neotob)! - ESLint 10 only.

  - Support for ESLint v9 is removed. The config requires `eslint@^10.4.0` (required by `eslint-plugin-unicorn` and `eslint-plugin-cypress`) and node `^22.22.2 || >=24.15.0` (required by `eslint-plugin-jsdoc`).
  - `eslint-plugin-react` is replaced with `@eslint-react/eslint-plugin` (`recommended-typescript` config), because `eslint-plugin-react` is no longer maintained and does not support ESLint v10. Rule ids change from `react/*` to `@eslint-react/*`, so `eslint-disable` comments and overrides for `react/*` rules have to be updated. `react/function-component-definition` and `react/jsx-filename-extension` have no equivalent and are gone. The `react.version` setting is removed, `@eslint-react` detects the installed React version.
  - `@eslint-react` rules that duplicate an enabled `eslint-plugin-react-hooks` rule (e.g. `@eslint-react/rules-of-hooks`) are disabled when `reactHooks` is enabled.
  - `eslint-plugin-unicorn` is updated from v65 to v80. Its recommended config enables many new rules, `unicorn/prevent-abbreviations` was renamed to `unicorn/name-replacements`. `unicorn/no-asterisk-prefix-in-documentation-comments` is disabled because it conflicts with the JSDoc comment style. `unicorn/prefer-await` is disabled because it also reports Cypress chains (`cy.get().then()`), which are not promises. `unicorn/filename-case` checks directory names since v78, the `components` (PascalCase) and `pages` (kebab-case) overrides only check file names as before.
  - `eslint-plugin-jsdoc` (v65), `eslint-plugin-cypress` (v7), `@next/eslint-plugin-next` (v16), `@eslint/js` (v10), `globals` (v17) and all other packages are updated.
  - The `@eslint/compat` dependency and the explicit `no-unassigned-vars`, `no-useless-assignment` and `preserve-caught-error` rules are removed, the rules are part of the `@eslint/js` v10 recommended config.

- [#26](https://github.com/collana-solutions/eslint-config/pull/26) [`6b12633`](https://github.com/collana-solutions/eslint-config/commit/6b126333d06c768b55aa616a381f679d1f446908) Thanks [@neotrow](https://github.com/neotrow)! - Two rules that can fail the lint of an existing project:

  - `@typescript-eslint/no-deprecated` as an error for TypeScript files, in every config that includes the TypeScript rules. Calls to deprecated APIs, for example TanStack Query's `fetchQuery` or Zod 4's `z.string().email()`, now fail the lint.
  - `promise/prefer-await-to-then` from `eslint-plugin-promise` as an error in the nextjs, react-library, typescript and javascript configs, behind the new `promise` option of `getConfig`. The cypress config leaves it out, because Cypress chains use `.then()` that are not promises.

  To upgrade first and fix the reports later, switch either rule off in your own config:

  ```js
  import collanaEslintConfig from "@collana-solutions/eslint-config";

  export default [
    ...collanaEslintConfig.configs.flat.nextjs,
    {
      rules: {
        "@typescript-eslint/no-deprecated": "off",
        "promise/prefer-await-to-then": "off",
      },
    },
  ];
  ```

## 3.2.0

### Minor Changes

- [#27](https://github.com/collana-solutions/eslint-config/pull/27) [`3388869`](https://github.com/collana-solutions/eslint-config/commit/33888694a9a1ff6bc4879cad282883e9603585ea) Thanks [@neotob](https://github.com/neotob)! - `typescriptStrict` option for `getConfig`, which uses the `strict` and `strictTypeChecked` configs of typescript-eslint instead of `recommended` and `recommendedTypeChecked`.

## 3.1.2

### Patch Changes

- [#29](https://github.com/collana-solutions/eslint-config/pull/29) [`7e92016`](https://github.com/collana-solutions/eslint-config/commit/7e92016fe61d86bf0431b0cc1459e2dc8870d528) Thanks [@neotob](https://github.com/neotob)! - `getConfig` and the built-in configs (`configs.flat.nextjs` etc.) are typed as ESLint's `Linter.Config[]` instead of typescript-eslint's `FlatConfig.ConfigArray`

## 3.1.1

### Patch Changes

- [#30](https://github.com/collana-solutions/eslint-config/pull/30) [`b020a85`](https://github.com/collana-solutions/eslint-config/commit/b020a851d859c043d0b141aa1f0118f540c80721) Thanks [@neotrow](https://github.com/neotrow)! - `@typescript-eslint/utils` is a declared dependency, because the published type declarations import its types. It is the version that `typescript-eslint` already installs, so no new package gets installed.

- [#30](https://github.com/collana-solutions/eslint-config/pull/30) [`b020a85`](https://github.com/collana-solutions/eslint-config/commit/b020a851d859c043d0b141aa1f0118f540c80721) Thanks [@neotrow](https://github.com/neotrow)! - The package is now published as `@collana-solutions/eslint-config`, from version 3.1.0 on. The rules and the exports (`configs.flat.*`, `getConfig`, `defaults`) are unchanged. To migrate, replace the old package with the new one:

  ```sh
  npm uninstall @neolution-ch/eslint-config-neolution
  npm install --save-dev @collana-solutions/eslint-config
  ```

  Then change the import in `eslint.config.mjs`. Before:

  ```js
  import neolutionEslintConfig from "@neolution-ch/eslint-config-neolution";

  export default [...neolutionEslintConfig.configs.flat.nextjs];
  ```

  After:

  ```js
  import collanaEslintConfig from "@collana-solutions/eslint-config";

  export default [...collanaEslintConfig.configs.flat.nextjs];
  ```

  The config objects are named `@collana-solutions/...` instead of `neolution/...`, for example `@collana-solutions/typescript`. The names only show up in `@eslint/config-inspector` and in ESLint's messages, so this matters only to a config that looks up these objects by name.

  `@neolution-ch/eslint-config-neolution` gets deprecated and receives no further releases.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.1.0] - 2026-10-15

### Added

- Every config object now has a `name` (e.g. `neolution/typescript`, `react/recommended`), which `npx @eslint/config-inspector` and ESLint's error messages show

### Removed

- The `parser` entry from the TypeScript `parserOptions`, it is not read by `@typescript-eslint/parser`. The resolved rules are unchanged

## [3.0.0] - 2026-10-14

### Added

- Support for ESLint v10 (the config now supports `eslint@^9.38.0 || ^10.0.0`)

### Changed

- Updated `eslint-plugin-unicorn` (v65), `eslint-plugin-jsdoc` (v63) and `eslint-plugin-cypress` (v6) to their latest majors that still support ESLint v9
- Enabled the rules that were newly added to the unicorn recommended config and disabled in 2.6.0 (`unicorn/isolated-functions`, `unicorn/no-immediate-mutation`, `unicorn/no-useless-collection-argument`, `unicorn/prefer-response-static-json`)
- Enabled `no-unassigned-vars`, `no-useless-assignment` and `preserve-caught-error`, which are part of the ESLint v10 recommended config, on ESLint v9 as well. `@eslint/js` stays on v9, because v10 requires ESLint v10 as a peer dependency
- Replaced `eslint-plugin-import` with its maintained fork `eslint-plugin-import-x`, which supports ESLint v10. The plugin is registered under the `import` name, so all rule ids stay `import/*` and existing `eslint-disable` comments and rule overrides keep working
- The import plugin settings moved from the `import/*` to the `import-x/*` namespace (`import-x/resolver-next`, `import-x/parsers`, `import-x/ignore`). Projects that override these settings themselves have to rename them, the resolvers additionally moved from `import/resolver` to `import-x/resolver-next`
- `eslint-plugin-react` is patched with `fixupPluginRules` instead of applying `fixupConfigRules` to the whole config, because the latter breaks the other (already ESLint v10 compatible) plugins
- `typescript` is now declared as a peer dependency (`>=4.8.4 <6.1.0`, the range supported by `typescript-eslint`). It was always required, but a missing or unsupported version (e.g. TypeScript v7) was not reported on install
- `prettier` and `eslint-plugin-prettier` are now optional peer dependencies (before, `prettier` was a required peer dependency and `eslint-plugin-prettier` a regular dependency). All built-in configs still enable the prettier rules, so projects using them have to install both packages. Projects that build their config with `getConfig({ ...defaults.<config>, prettierRecommended: false })` no longer need them. A clear error is thrown when the prettier rules are enabled but the packages are missing
- The built-in configs (`configs.flat.nextjs` etc.) are now created when they are first accessed instead of when the package is imported

### Removed

- Support for node < 22.13, required by `eslint-plugin-jsdoc`
- The deprecated `config()` helper from `typescript-eslint`, replaced by `defineConfig()` from `eslint/config`. The resolved config is unchanged, the exported types stay the same
- The `@eslint/eslintrc` dependency, it is no longer needed now that no config is loaded through `FlatCompat`

### Fixed

- Plugins, resolvers and the TypeScript parser are no longer referenced by name but imported directly. Names were resolved relative to the consuming project's working directory, so linting failed with "ESLint couldn't find the plugin", "invalid interface loaded as resolver" or "Cannot find module '@typescript-eslint/parser'" whenever a package manager did not hoist our dependencies into the consumer's root `node_modules` (pnpm without hoisting, yarn pnp). This affected every preset, including ones that do not use Next.js

## [2.6.0] - 2026-10-06

### Changed

- Updated all packages within their ESLint v9 compatible majors, notably `eslint-plugin-unicorn` (v63), `eslint-plugin-jsdoc` (v62) and `@eslint/compat` (v2)
- The config now requires `eslint@^9.38.0` (required by `eslint-plugin-unicorn`) and node `^20.19.0 || ^22.13.0 || >=24` (required by `@eslint/compat` and `eslint-plugin-jsdoc`)
- `@eslint/js` and `globals` are now regular dependencies instead of dev/transitive dependencies, both are imported at runtime
- `prettier` is now declared as a peer dependency, it is required by `eslint-plugin-prettier`
- The rules newly added to the unicorn recommended config (`unicorn/isolated-functions`, `unicorn/no-immediate-mutation`, `unicorn/no-useless-collection-argument`, `unicorn/prefer-response-static-json`) are disabled for now, they will be enabled with the next major release

### Removed

- The unused dev dependencies `tsx` and `@types/eslint-config-prettier`

### Fixed

- Pinned `eslint-plugin-cypress` to `~5.3.0`, because `5.4.0` accidentally includes the breaking changes of v6 and removes the `eslint-plugin-cypress/flat` export this config imports

## [2.5.0] - 2026-06-10

### Added

- Unicorn unopinionated preset

## [2.4.0] - 2026-04-23

### Changed

- Adjusted "import/resolver" project setting with full tsconfig.json path

## [2.3.0] - 2025-12-23

### Changed

- Updated all packages
- Adjusted "react/jsx-no-useless-fragment" to allow expressions

### Removed

- Adjusted the previous more restricted rules "max-lines" and "complexity" to the default-recommended.

## [2.2.0] - 2025-07-15

### Changed

- Adjusted Javascript rule set according the Typescript rule set
- tsconfigRootDir defaults to the tsconfig.json directory searched recusively starting from process.cwd()
- Adjusted "unicorn/no-useless-undefined" to allow undefined arrow functions
- Adjusted "@typescript-eslint/no-unused-vars" to allow unused variables starting with "\_" (TypeScript style: https://typescript-eslint.io/rules/no-unused-vars/#faqs)

## [2.1.0] - 2025-04-10

### Added

- Added `release-it.json` for release management
- Added `jest` ruleset

## [2.0.0] - 2025-03-04

### Changed

- :boom: Migrate to eslint 9 and flat config
- Switch to release-it for release management

## [1.3.0] - 2022-12-13

### Changed

- Disabled "@typescript-eslint/non-nullable-type-assertion-style" rule

## [1.2.0] - 2022-10-27

### Added

- Added typescript to the import/resolver
- Added deprecated React types to the "ban-types" rule
- Added "complexity" rule with a maximum of 20
- Added "max-lines" rule with a maximum of 300 lines

### Changed

- Updated "no-empty-function" rule to not allow any empty function
- Updated "quotes" rule by using the typescript version
- Updated "react/no-unstable-nested-components" rule to allow component creation inside component props

## [1.1.0] - 2022-10-17

### Added

- Added MIT license
- Enable react-hooks rules

## [1.0.0] - 2022-10-06

### Added

- Initial release

[3.1.0]: https://github.com/neolution-ch/eslint-config-neolution/compare/3.0.0...3.1.0
[3.0.0]: https://github.com/neolution-ch/eslint-config-neolution/compare/2.6.0...3.0.0
[2.6.0]: https://github.com/neolution-ch/eslint-config-neolution/compare/2.5.0...2.6.0
[2.5.0]: https://github.com/neolution-ch/eslint-config-neolution/compare/2.4.0...2.5.0
[2.4.0]: https://github.com/neolution-ch/eslint-config-neolution/compare/2.3.0...2.4.0
[2.3.0]: https://github.com/neolution-ch/eslint-config-neolution/compare/2.2.0...2.3.0
[2.2.0]: https://github.com/neolution-ch/eslint-config-neolution/compare/2.1.0...2.2.0
[2.1.0]: https://github.com/neolution-ch/eslint-config-neolution/compare/2.0.0...2.1.0
[2.0.0]: https://github.com/neolution-ch/eslint-config-neolution/compare/1.3.0...2.0.0
[1.3.0]: https://github.com/neolution-ch/eslint-config-neolution/compare/1.2.0...1.3.0
[1.2.0]: https://github.com/neolution-ch/eslint-config-neolution/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/neolution-ch/eslint-config-neolution/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/neolution-ch/eslint-config-neolution/compare/5f308ef87fa2a779e56cb6af4510baf6e2deeb23...1.0.0
