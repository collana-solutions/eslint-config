---
"@collana-solutions/eslint-config": major
---

ESLint 10 only.

- Support for ESLint v9 is removed. The config requires `eslint@^10.4.0` (required by `eslint-plugin-unicorn` and `eslint-plugin-cypress`) and node `^22.22.2 || >=24.15.0` (required by `eslint-plugin-jsdoc`).
- `eslint-plugin-react` is replaced with `@eslint-react/eslint-plugin` (`recommended-typescript` config), because `eslint-plugin-react` is no longer maintained and does not support ESLint v10. Rule ids change from `react/*` to `@eslint-react/*`, so `eslint-disable` comments and overrides for `react/*` rules have to be updated. `react/function-component-definition` and `react/jsx-filename-extension` have no equivalent and are gone. The `react.version` setting is removed, `@eslint-react` detects the installed React version.
- `@eslint-react` rules that duplicate an enabled `eslint-plugin-react-hooks` rule (e.g. `@eslint-react/rules-of-hooks`) are disabled when `reactHooks` is enabled.
- `eslint-plugin-unicorn` is updated from v65 to v80. Its recommended config enables many new rules, `unicorn/prevent-abbreviations` was renamed to `unicorn/name-replacements`. `unicorn/no-asterisk-prefix-in-documentation-comments` is disabled because it conflicts with the JSDoc comment style. `unicorn/prefer-await` is disabled because it also reports Cypress chains (`cy.get().then()`), which are not promises. `unicorn/filename-case` checks directory names since v78, the `components` (PascalCase) and `pages` (kebab-case) overrides only check file names as before.
- `eslint-plugin-jsdoc` (v65), `eslint-plugin-cypress` (v7), `@next/eslint-plugin-next` (v16), `@eslint/js` (v10), `globals` (v17) and all other packages are updated.
- The `@eslint/compat` dependency and the explicit `no-unassigned-vars`, `no-useless-assignment` and `preserve-caught-error` rules are removed, the rules are part of the `@eslint/js` v10 recommended config.
