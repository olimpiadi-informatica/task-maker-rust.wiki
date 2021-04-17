Just an internal note on how to make a release:

## Steps

- Choose the new version, e.g. `0.4.2`
- Update the version inside the repo: `./tools/update_version.sh 0.4.2`
- Run the tests (to update `Cargo.lock`): `cargo test --all`
- Commit the changes: `git add -A && git commit -am "v0.4.2"`
- Push the release: `git push`
- Make a new release: https://github.com/edomora97/task-maker-rust/releases/new

## Release format

**Tag**: `v0.4.2`

**Title**: `v0.4.2`

**Body**:
```
## Changes

- The list of changes
```