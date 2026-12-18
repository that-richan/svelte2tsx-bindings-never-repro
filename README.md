# svelte2tsx bindings type repro

Reproduction for https://github.com/sveltejs/language-tools/issues/3303.

```sh
npm install
npm run check   # svelte-check --tsgo
npm run tsc     # tsc --noEmit --runExternalCode
```

Both report:

```
src/Field.svelte(26,53): error TS2344: Type 'any' does not satisfy the constraint 'never'.
  This location is in virtual code produced by the content mapper '@sveltejs/ts-content-mapper@0.2.1' and has no corresponding location in the original file.
```

The error goes away with https://github.com/sveltejs/language-tools/pull/3304.
