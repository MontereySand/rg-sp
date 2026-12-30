# Porting for RG SP

Read [README.md](README.md) and [PORTING.md](PORTING.md) first. Confirm the exact device and the user's SLOT and BaseOS versions. The patch is a reference for a clean pinned SLOT source tree; it is not a reason to replace a newer or working feature.

- Translate the requested change into the smallest touched paths. Follow existing input, rendering and persistence calls. Keep ordinary pause, power and lid handling intact.
- Before changing saves, map runtime saves, automatic resume and numbered states separately. Preserve slot 1 on failed writes and do not overwrite the manual slots as a side effect. Ask before a migration that can destroy data.
- Use a disposable source checkout and generated test fixtures. Start with patch preflight. If it conflicts, stop and inspect the equivalent target paths; do not force hunks, load a user's saves, flash firmware, or run this on a mounted card.
- Report the exact base, files changed, checks run and hardware limits. Stop at a tested source change; don't install onto media or push for the user.
