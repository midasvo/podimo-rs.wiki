# podimo-rs

podimo-rs is a self-hosted proxy that turns your [Podimo](https://podimo.com) shows and audiobooks into regular RSS feeds. You run it yourself, log in with your own Podimo account, and subscribe to the feeds in any podcast app or in Audiobookshelf.

It's a Rust rewrite of [ThijsRay/podimo](https://github.com/ThijsRay/podimo). The [README](https://github.com/midasvo/podimo-rs#readme) is the short version. This wiki has the details.

## Who it's for

- Podimo subscribers who want to listen in their own podcast app.
- People who run an instance for themselves or a small group.
- Rust developers who want to work on the code.

## Where to start

| You want to | Read |
| --- | --- |
| Listen to your Podimo shows in your own app | [[Installation]], then [[Getting Started]] |
| Run an instance for yourself or a small group | [[Configuration]], [[Security]] and [[Reverse Proxy]] |
| Work on the code | [[How It Works]], then [[Contributing]] |

Something doesn't work? See [[Troubleshooting]].

## What you need

- A Podimo account with a subscription, and a password for it. If you log in to Podimo with Apple, Facebook or Google, [[Getting Started]] explains how to set a password.
- A computer or server that can run a Docker container.

## An unofficial project

podimo-rs is not made by Podimo and is not affiliated with Podimo. It logs in with your own account, so you need your own subscription.

Feeds are private by default: each feed tells podcast directories not to list it. By default your feed URL also contains your Podimo password, so treat it like one. [[Security]] explains why.

## Credits and license

- The original Python project, [ThijsRay/podimo](https://github.com/ThijsRay/podimo), is by Thijs Raymakers (2022–2023).
- The Rust rewrite is by Midas van Oene (2025–2026).

podimo-rs is licensed under the [EUPL-1.2](https://github.com/midasvo/podimo-rs/blob/main/.github/LICENCE.txt).

## Next

Start with [[Installation]].
