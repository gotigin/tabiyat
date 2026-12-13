# Tabiyat

Tabiyat (tabiyat.shop) — local-first pharmacy / chemist operating system.

This repository is a **standalone Cargo workspace** for one product: the
desktop/Android app (`apps/tabiyat`), the product website
(`sites/tabiyat`), and the optional cloud API
(`services/tabiyat-cloud`).

Makepad 2 is vendored via `./scripts/setup-makepad.sh` (not committed).

## Quick start

```bash
./scripts/setup-makepad.sh    # Makepad 2 at the pinned commit + patches/makepad → vendor/makepad
cargo tabiyat-dev             # desktop app, live-dev
```

Website: `./sites/tabiyat/scripts/preview-web.sh` (the site with its local stack)
or `./sites/tabiyat/scripts/run-web.sh` (the site alone).

Checks before a push: `./scripts/product-cert.sh --tier=fast`.

## What a fresh checkout also needs

None of these is committed, and `setup-makepad.sh` creates none of them:

- **`Wadhu/wadhu-workspace`, two folders up.** The app takes `wadhu-sms-client` by
  path (`apps/tabiyat/Cargo.toml`: `../../../../Wadhu/…`), so this repository must
  sit at `<base>/<folder>/tabiyat` with `<base>/Wadhu/wadhu-workspace` present.
- **`vendor/makepad-full`** — a full Makepad checkout for `cargo-makepad`. The
  website scripts (run / preview / deploy) and the Android scripts build with it.
  `scripts/android-env.sh` clones one when it finds none; the website scripts
  expect it to be there.
- **`services/tabiyat-cloud/.env.development`** for the local stack — copy
  `.env.example` (see `services/tabiyat-cloud/README.md`). Never commit it.

## Doctrine

One concrete product. No shared product crate with other Gotigin apps.
Copy-then-diverge if you need code from a sibling product.

History before 2026-12-13 is in the old shared workspace,
[gotigin/kumkaj-monorepo](https://github.com/gotigin/kumkaj-monorepo).
