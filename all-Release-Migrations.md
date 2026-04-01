## Migrate to v5.x (see [v5.0.0](https://github.com/lerna-lite/lerna-lite/releases/tag/v5.0.0)) (2026-04-02)

#### New Requirements

- Node **`^22.17.0 || >=24.0.0`** is now required

#### Changes

1. removed the Conventional Changelog legacy API that allowed reading config from external file (it was deprecated years ago). It is now accepting only configuration through `lerna.json` file (when using custom `changelogPreset`).
   - for users of [Commitlint](https://github.com/conventional-changelog/commitlint) and/or `conventional-changelog-conventionalcommits`, please make sure to update to their latest versions to avoid any problems
2. last year `lerna publish --remove-package-fields` option was renamed and its old name deprecated, it is now officially removed. This mean that only the new option name is now valid, so make sure to use:
   - **[`--strip-package-keys`](https://github.com/lerna-lite/lerna-lite/tree/main/packages/publish#--strip-package-keys-keys)**
3. NodeJS requirement is now `^22.17.0 || >=24.0.0` which is allowing us to use even more native NodeJS code (e.g. `util.styleText()` and `import.meta.dirname`)

---

## Migrate to v4.x (see [v4.0.0](https://github.com/lerna-lite/lerna-lite/releases/tag/v4.0.0)) (2025-03-28)

#### New Requirements

- Node **`^20.17.0 || >=22.9.0`** is now required

#### Details

Here are the main changes:
1. upgrade of all conventional-changelog dependencies to their latest major versions, that shouldn't impact you **unless** you are using `conventional-changelog-conventionalcommits` and if you are, then make sure to use v8.0 because older versions will probably fail.
2. Canary Releases a had long standing issue because it was implemented with `+{SHA}` and the NPM team at some point started discarding any chars past a `+` symbol, making these Lerna releases pretty much useless, so we now switched to using `.{SHA}` and this should make the Canary Releases much more usable
3. NodeJS requirement got bumped to `^20.17.0 || >=22.9.0` and you might wonder, why the big jump? Well, you should ask the question to the NPM team since all their latest packages (i.e. `@npmcli/arborist`, `npm-packlist`, ...) got bumped to that new Node requirement and I'm just keeping up with them...

---

## Migrate to v3.x (see [v3.0.0](https://github.com/lerna-lite/lerna-lite/releases/tag/v3.0.0)) (2023-11-26)

#### New Requirements

- **Node >=18.0.0** is now required 
- the `lerna run --use-nx` was deprecated in 2.0 and is now removed
- the `lerna version` option `--skip-bump-only-release` (singular) was renamed to `--skip-bump-only-releases` (plural) to better represent the command which is only useful in `independent` mode

#### Changes
I decided to remove `lerna run --use-nx` option in order to keep Lerna-Lite as light as possible and to remove any Nx related code from the project. If you wish to use Nx and Lerna together, then I strongly suggest that you use the original Lerna since it is supported by the same team and the latest version of Lerna also has a hard dependency on Nx. 

---

## Migrate to v2.x (see [v2.0.0](https://github.com/lerna-lite/lerna-lite/releases/tag/v2.0.0)) (2023-04-14)

#### New Requirements

- **Node >=16.15.0** and **NPM >=8.5.0** are now required 
- The `version` and `publish` commands **are now optional**, like all other Lerna-Lite commands
  - see migration below

#### Changes
- Lerna `version` & `publish` commands are now optional
  - you need to install them separately to use them `npm i @lerna-lite/version -D` or `npm i @lerna-lite/publish -D`
- `--git-dry-run` option was renamed to `--dry-run` 
