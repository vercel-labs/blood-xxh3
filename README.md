# xxh3

Pure-Blood implementation of the **XXH3** non-cryptographic hash algorithm (both 64-bit `XXH3_64bits` and 128-bit `XXH3_128bits` / `XXH128` variants).

> Status: scaffolded — not implemented yet.

## Development

```sh
blood check
blood test
blood lint
```

## Notes

- Not cryptographic; do not use for adversarial or security-sensitive hashing.
- Follows Blood's [Lexicon naming rules](https://github.com/anomalyco/blood/blob/HEAD/docs/lexicon.md) (`blood-lint.json` enables `"lexicon": true`).
