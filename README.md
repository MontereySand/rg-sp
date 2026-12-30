# RG SP customizations for SLOT

Unofficial changes for the **Anbernic RG SP**, based on [SLOT](https://github.com/slot-cfw/slot) on [BaseOS](https://github.com/pvaibhav/BaseOS). You need a working BaseOS + SLOT setup already. This is not for the RG35XX SP or RG34XX SP. Use the upstream projects' instructions for the base system.

This kit contains source changes for `1.16.0.4-tv6`, not an installer. For the matching source baseline, see [Porting and checks](PORTING.md). For a newer SLOT checkout, use the table to find the behavior you want and use any equivalent the target already has.

| Change | Where to look in [the patch](patches/slot-tv6.patch) | What to check |
|---|---|---|
| Three numbered saves in Pause → Save states | `save_panel.rs`, `app/save_points.rs`, `points.rs` | Left/right selects a slot, up/down selects an action, X asks to delete. Title Screen becomes Restart on the same row when confirmed. |
| Hold M saves before the cartridge comes out | `app.rs`, `frontend.rs`, `session.rs` | Slot 1 updates; slots 2 and 3 stay manual. A failed write keeps the game seated. The stock fade and reverse movement start from the current screen. |
| Shelf labels arrive without stopping scrolling | `cart_faces.rs`, `label_cache.rs` | Scroll before labels finish. Only the current cartridge gets its finished art. |
| Lid and power still work during a label rebuild | `frontend.rs`, `session.rs`, `card/System/lid.sh` | Close and reopen during rebuild; reopen during watchdog preparation cancels shutdown. This is separate from SLOT's onscreen sleep handling. |
| Failed boot-logo writes can retry | `bootlogo.rs`, `main.rs` | The installed marker changes only after a successful update or a matching logo. |
| Optional offline SLOT build | `crates/slot/Cargo.toml` and the `offline` branches | No saved Wi-Fi settings, link actions or art work should restart network services in this profile. |

In-game saves and save states are different files. Keep the originals and test on disposable progress. The offline BaseOS settings on the reference device are context, not a new BaseOS build or a prerequisite for porting the pause menu.

**For an agent:** “Read AGENTS.md and PORTING.md. Port only the three-slot pause menu to my checked-out SLOT revision. Reuse my save paths, tell me if the state formats differ, and prove it with temporary saves. Don't touch my SD card.”

No ROMs, BIOS files, cores, update packages, personal collections or saves are included. [Credits and licenses](NOTICE.md).
