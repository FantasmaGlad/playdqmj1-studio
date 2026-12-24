# Contributing

The rules are those of PlayDQMJ1: [FantasmaGlad/playdqmj1-client, CONTRIBUTING.md](https://github.com/FantasmaGlad/playdqmj1-client/blob/main/docs/CONTRIBUTING.md). Contributions are accepted under the [MIT license](../LICENSE). Vulnerabilities: [SECURITY.md](SECURITY.md).

This repository takes no code yet. What is known of the game belongs to [playdqmj1-decomp](https://github.com/FantasmaGlad/playdqmj1-decomp). Apart from the cover art of the readme, no text, model, image or sound of the game enters this repository.

The checks a pull request must pass here:

```bash
.github/scripts/mirror-test.sh
shellcheck .github/scripts/*.sh
actionlint
zizmor --persona auditor --offline .github
```
