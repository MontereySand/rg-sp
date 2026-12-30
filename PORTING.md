# Porting the RG SP changes

## Start with your own software

Use upstream [BaseOS for the RG SP](https://github.com/pvaibhav/BaseOS/releases/tag/v1.6.0) and [SLOT](https://github.com/slot-cfw/slot). A running card is not a source checkout. Work off-card. For matching source, use a disposable checkout of SLOT v1.16.0 at `8fbc6084ece5bc9b4b18a0fb6ef423df21606f49`. The reference card had BaseOS 1.6.0, one TF1 card and an offline setup that ran without Wi-Fi, Bluetooth or automatic time. This repo changes SLOT only. Use upstream for OS installation, revisions and runtime cores/assets.

In the disposable SLOT source root, with `KIT` set to the absolute path to this repo:

```sh
git apply --check "$KIT/patches/slot-tv6.patch" &&
  git apply "$KIT/patches/slot-tv6.patch"
```

If the first command fails, stop. Check the pinned commit, local changes and whether the patch is already applied. For a different release, find the equivalent function with your agent and port that behavior. Don't force changed context or apply a single screen change without looking at its callers. Discard the scratch checkout to undo a source-only trial.

## Keep the behavior you already have

- **Pause UI and states:** Start with `crates/slot-ui/src/save_panel.rs` and `crates/slot/src/app/save_points.rs`. Check the state layer in `points.rs` and input dispatch before moving UI alone. Preserve the user's in-game save and compatibility with the running core. Hold M captures once, writes resume and numbered slot 1, and clears the cartridge only after successful persistence. Deletion is explicit; slots 2 and 3 are not recycled automatically.
- **Shelf, power and logo:** `cart_faces.rs` polls visible cart art; stale results never replace current art. In `frontend.rs`, `session.rs` and `card/System/lid.sh`, rebuild progress cannot suppress power/sleep. A closed lid is checked just before shutdown, not only when the timeout starts. `bootlogo.rs` remembers only confirmed bytes; do not copy the logo or its cache from another card.
- **Offline and shelves:** Prefer normal upstream options when available. The included SLOT offline feature suppresses network behavior in the launcher; it does not configure BaseOS networking. For a smaller library, a user with curated collections can set shelf order to GBA, GBC, GB and use local relative keys such as `gba/Demo`. This does not move games, create ROMs, reset state or require an All Games shelf.

## Check without a card

Use Rust 1.96.1 on ARM64 Linux with the normal upstream build prerequisites and a populated Cargo cache for `--offline`. Use an isolated Linux container with no host mounts, devices or external network for the shell checks; they stand in for device paths and power tools. No ROM, BIOS or physical SD is needed.

```sh
sh card/test-lid.sh
sh card/test-launch.sh
cargo test --locked --offline -p slot --no-default-features --features device,offline   --test offline --test save_points --test header_index_boot --test bootlogo --bin slot -- --test-threads=2
for test in frontend::tests::rebuild cart_faces::tests bootlogo::tests points::tests; do
  cargo test --locked --offline -p slot --no-default-features --features device,offline --lib "$test" || exit 1
done
SLOT_VERSION=1.16.0.4-tv6 cargo build --locked --offline --profile device   -p slot --no-default-features --features device,offline
```

On the pinned public source, patch replay, both shell harnesses, 49 focused Rust tests, the ARM64 build and initialization of a disposable data folder passed. No handheld was used for this check. For any subsequent hardware trial, use your own spare setup and disposable data. Check cold boot, label scrolling, pause, valid and failed save-state operations, Hold M, reopening the lid, and normal shutdown. Keep your original card and matching launcher/core files so you can return to your earlier setup; use upstream guidance for device maintenance.
