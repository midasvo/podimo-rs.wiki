# Contributing

This page gets you from a fresh clone to a change that passes CI. For a map of the code, read [CLAUDE.md](https://github.com/midasvo/podimo-rs/blob/main/CLAUDE.md) and [[How It Works]].

**You need:**

- Rust 1.88 or newer, with `rustfmt` and `clippy`. 1.88 is the minimum in `Cargo.toml`; CI builds with the current stable Rust.
- `ffmpeg` and `ffprobe` on your `PATH`. The transcode tests run both.
- On Windows with the GNU toolchain, also `dlltool` from MinGW-w64 on your `PATH`.

## Run it

```bash
git clone https://github.com/midasvo/podimo-rs.git
cd podimo-rs
cp .env.example .env
cargo run --bin podimo-rs
```

It listens on <http://127.0.0.1:12104>. [[Configuration]] lists all settings.

## Check your change like CI does

CI runs these on every pull request and on every push to `main`:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --all --locked
```

CI also sets `RUSTFLAGS="-D warnings"` for all steps, so a warning in test code fails the build too. To match that locally:

```bash
RUSTFLAGS="-D warnings" cargo test --all --locked
```

## Tests

- Unit tests sit next to the code. Integration tests are in `crates/podimo-rs/tests/`.
- The integration tests mock Podimo's API with [wiremock](https://crates.io/crates/wiremock). The mock answers by the operation name in the GraphQL query: `AuthorizationPreregisterUser`, `OnboardingQuery`, `AuthorizationAuthorize`, `ChannelEpisodesQuery`, `AudiobookResultsQuery` and `ShortLivedAudiobookMediaUrlQuery`.
- Tests build a `Config` directly, with `graphql_url` pointing at the mock server, instead of setting environment variables. That keeps tests that run in parallel apart.
- Tests that render feeds fill the file-size cache in advance, so no HEAD request leaves the machine.
- The transcode tests in `podimo/hls.rs` make a test tone with ffmpeg, convert it, and check the result: the MP3's bitrate, and the M4A's structure and length, with ffprobe.
- To try a running instance against your own mock, set `PODIMO_GRAPHQL_URL` to the mock's address.

## Dependency updates

[Renovate](https://docs.renovatebot.com/) keeps dependencies current; its settings are in `.github/renovate.json5`.

- Every Monday before 08:00 (Europe/Amsterdam), it opens a lock file update with everything the `Cargo.toml` version ranges allow, and merges it itself once CI passes. That way `latest` picks up compatible crate releases every week.
- Versions outside a `Cargo.toml` range are breaking changes. They get their own pull request, which is merged by hand. So do Docker updates and GitHub Actions updates.
- The `renovate-config.yml` workflow validates `.github/renovate.json5` whenever it changes.
- The image workflow doesn't run on pull requests. After merging a GitHub Actions update, watch its run on `main`.

## Releases

1. Set the new version in `crates/podimo-rs/Cargo.toml`, build once so `Cargo.lock` follows, and commit that as `chore: release X.Y.Z`.
2. Create an annotated tag and push it:

   ```bash
   git tag -a vX.Y.Z -m vX.Y.Z
   git push origin vX.Y.Z
   ```

3. The tag starts the image workflow. It builds linux/amd64 and linux/arm64 on native runners and publishes the tags `X.Y.Z` and `X.Y`. `latest` and `main` only follow pushes to `main`.
4. Write the release notes on GitHub. The 1.2.0 notes are a model: what's new, how to upgrade, and the Docker tags.

## Commit messages

Commits use the form `type(scope): summary`, for example `fix(cache): …`, `feat(stream): …`, `docs: …` or `ci: …`.

## Next

- [[How It Works]] for the request flow and the caches.
- [Open issues](https://github.com/midasvo/podimo-rs/issues) to find something to work on.
