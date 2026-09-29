This page gets you from a fresh clone to a change that passes CI. For a map of the code, read [CLAUDE.md](https://github.com/midasvo/podimo-rs/blob/main/CLAUDE.md) and [[How It Works]].

## Dev container

The easiest way in is the [dev container](https://containers.dev) in `.devcontainer/`. It has everything the build and the tests need, so you don't have to install Rust, a C compiler or ffmpeg. Open it with one of these:

- **GitHub Codespaces:** use the *Open in GitHub Codespaces* button in the [README](https://github.com/midasvo/podimo-rs#development). It runs in your browser, so there's nothing to install.
- **Zed:** open your checkout and accept the prompt to open it in a dev container. You need Docker.
- **VS Code:** install the Dev Containers extension and run *Dev Containers: Reopen in Container*. You need Docker.

It's Debian bookworm with Rust, `rustfmt`, `clippy`, `rust-analyzer` and ffmpeg. The Docker image of podimo-rs uses the same Debian release, so the tests run against the same ffmpeg.

Good to know:

- `target/` is a Docker volume, one per checkout. That's faster than a folder shared from Windows or macOS, and keeps the container's build apart from a native one. Old volumes stay behind. To list them, and remove one you no longer need:

  ```bash
  docker volume ls --filter name=podimo-rs-target
  docker volume rm <name>
  ```

- `cargo run` answers on <http://localhost:12104>. The container publishes the port on your machine's loopback address only, so other devices on your network can't reach it. In Codespaces, open the port from the Ports view.
- The container sets `PODIMO_BIND_HOST=0.0.0.0:12104`, and that wins over `.env`: the published port arrives on the container's network interface, not on its loopback.
- `.gitattributes` checks text files out with LF, on Windows too. That way git in the container, which has no `core.autocrlf`, doesn't see a Windows checkout as modified.
- After you change `.devcontainer/`, rebuild the container: *Dev Containers: Rebuild Container* in VS Code, *Codespaces: Rebuild Container* in Codespaces. Zed doesn't rebuild it by itself: stop the container (`docker kill <container>`), then open the folder in the container again.

If something goes wrong, see the Dev container section of [[Troubleshooting]].

## Without the dev container

You need:

- Rust 1.88 or newer, with `rustfmt` and `clippy`. 1.88 is the minimum in `Cargo.toml`; CI builds with the current stable Rust.
- A C compiler. Some dependencies build C code.
- `ffmpeg` and `ffprobe` on your `PATH`. The transcode tests run both.
- On Windows with the GNU toolchain, also `dlltool` from MinGW-w64 on your `PATH`.

## Run it

```bash
git clone https://github.com/midasvo/podimo-rs.git
cd podimo-rs
cp .env.example .env
cargo run --bin podimo-rs
```

In the dev container, the terminal opens in your checkout, so skip `git clone` and `cd`.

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

When a pull request or a push to `main` changes `.devcontainer/`, the Dev container workflow also builds the dev container and runs fmt, clippy and the tests in it. That way a change there can't break the container unnoticed.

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
- Renovate also updates the dev container's base image in `.devcontainer/Dockerfile`. Merge those by hand too, like other Docker updates, once the Dev container workflow passes.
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
