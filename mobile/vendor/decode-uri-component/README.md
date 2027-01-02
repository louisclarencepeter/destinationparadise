# decode-uri-component 0.5.1 — CommonJS compatibility

This is the MIT-licensed upstream `decode-uri-component@0.5.1` decoder, vendored
for Expo Router 57's `query-string@7.1.3` dependency. Its older decoder is affected
by [GHSA-vcc3-ghjq-m6fr](https://github.com/advisories/GHSA-vcc3-ghjq-m6fr): malformed
percent-encoded input can consume excessive CPU while parsing an incoming link.

Upstream 0.5.0 fixed that decoder, and 0.5.1 also fixes
[GHSA-qr28-fpjm-wq7f](https://github.com/advisories/GHSA-qr28-fpjm-wq7f) by decoding each
percent-encoded run in a single pass. Upstream exports only ESM. `query-string@7.1.3` expects
`require('decode-uri-component')` to be callable. A direct override to the ESM
release breaks that contract. This package makes exactly these compatibility changes:

- Rename upstream `index.js` to `index.cjs` and replace its single
  `export default function decodeUriComponent(` with
  `module.exports = function decodeUriComponent(`. The decoder algorithm is unchanged.
- Adapt the declaration to `export = decodeUriComponent` and set the CommonJS
  package entry. Preserve the upstream MIT license in `LICENSE`.

Source: upstream v0.5.1,
downloaded from `https://registry.npmjs.org/decode-uri-component/-/decode-uri-component-0.5.1.tgz`
on 2027-01-02. Tarball integrity:

```
sha512-vWHQkXgg2cE3BB4rR0c+PYw9BCQzLoNIRMI7AunIkZst74tw/vpPp7VLoYtsR/cy1f55g3XDWUslfeCZjiZJyA==
```

SHA-256 of original `index.js`:
`6a86ac891edf15c5efa0841ebb31935e3669d58b98318b57d7b08a4530317cb0`.
SHA-256 of transformed `index.cjs`:
`e82696ecdf0ee2c25bd90169cc7915e552d2ccb82a5006c55bc17aecdb55b919`.

The application's direct `file:vendor/decode-uri-component` dependency and
`$decode-uri-component` npm override route all transitive consumers here.
The source and lockfile must be included in EAS archives; no postinstall script,
remote Git dependency, or build-time code download is needed.

`test/router-decoder.test.ts` exercises the installed query parser and Expo Router
directly, verifies valid/malformed text handling, and runs the formerly expensive
input in a separate process with a time limit. Remove this local package and its
override once Expo Router adopts a compatible fixed upstream decoder.
