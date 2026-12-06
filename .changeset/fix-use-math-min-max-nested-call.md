---
"@biomejs/biome": patch
---

Fixed [#12808](https://github.com/biomejs/biome/issues/12808): [`useMathMinMax`](https://biomejs.dev/linter/rules/use-math-min-max/) now treats unshadowed `Math.min()` and `Math.max()` calls as idempotent when checking fix repeatability, allowing nested min/max ternaries to be fixed across passes when their inner arguments are side-effect-free.
