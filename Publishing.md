1. Update `Cargo.toml` and `CHANGELOG.md` to the new version.
1. `git commit -m "Set version: XXXXXX"`]
1. Login to [crates.io](https://crates.io/) with your Github username.
1. `cargo publish`
1. `git tag vXXXXXX` (mind the leading `v`)
1. `git push && git push --tags`