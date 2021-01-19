1. Update `Cargo.toml` and `CHANGELOG.md` to the new version.
1. Update lockfile: `cargo check`
1. `git commit -m "Set version: XXXXXX"`]
1. Login to [crates.io](https://crates.io/) with your Github username. If you are a new user, you'll need to login and go to [https://crates.io/me](https://crates.io/me) to verify your email address, and generate a new token. You can then `cargo login <token>`.
1. `cargo publish`. If it fails, you need to verify your email first, and/or be invited as an owner of the project to be able to publish.
1. `git tag vXXXXXX` (mind the leading `v`)
1. `git push && git push --tags`