---
"@biomejs/biome": minor
---

Added an `ignore` option to [`noUndeclaredDependencies`](https://biomejs.dev/linter/rules/no-undeclared-dependencies/) for packages provided by the runtime ([#11012](https://github.com/biomejs/biome/issues/11012)).

For example, VS Code extensions can set `"ignore": ["vscode"]` to import `vscode` without declaring it in `package.json`. Other packages are still checked.
