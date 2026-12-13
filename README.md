# Tabiyat

Tabiyat (tabiyat.shop) — local-first pharmacy / chemist operating system.

This repository is a **standalone Cargo workspace** for one product: the
desktop/Android app (`apps/tabiyat`), the product website
(`sites/tabiyat`), and the optional cloud API
(`services/tabiyat-cloud`).

Makepad 2 is vendored via `./scripts/setup-makepad.sh` (not committed).

## Quick start

```bash
./scripts/setup-makepad.sh
./tabiyat-dev
```

Website preview: `./sites/tabiyat/scripts/run-web.sh`

## Doctrine

One concrete product. No shared product crate with other Gotigin apps.
Copy-then-diverge if you need code from a sibling product.

App (desktop live-dev): `cargo tabiyat-dev`
