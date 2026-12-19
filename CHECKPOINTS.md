# Apartment checkpoints

Each checkpoint is a Git commit of `Apartment.blend` plus a folder in `checkpoints/` with a short description of what changed and pictures.

| # | Date | Checkpoint | What changed |
|---|---|---|---|
| 001 | 2026-12-19 | [Base apartment](checkpoints/001-base-apartment/README.md) | All rooms at real measurements, windows (arched in reception), bedroom balcony, HDF and tile floors |

## Going back to a checkpoint

See all checkpoints:

```powershell
git log --oneline
```

Get the Blender file as it was at a checkpoint (replace `<id>` with the id from the list), after closing it in Blender:

```powershell
git restore --source <id> Apartment.blend
```
