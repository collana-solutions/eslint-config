---
"@collana-solutions/eslint-config": major
---

Two rules that can fail the lint of an existing project:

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
