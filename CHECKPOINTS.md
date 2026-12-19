# Apartment checkpoints

Each checkpoint is a Git commit of `Apartment.blend` plus a folder in `checkpoints/` with a short description of what changed and pictures.

| # | Date | Checkpoint | What changed |
|---|---|---|---|
| 001 | 2026-12-19 | [Base apartment](checkpoints/001-base-apartment/README.md) | All rooms at real measurements, windows (arched in reception), bedroom balcony, HDF and tile floors |
| 002 | 2026-12-19 | [Reception & kitchen floors and lights](checkpoints/002-reception-kitchen-floors/README.md) | SPC walnut 18×122 in reception and corridor, 20×20 fish-scale tiles in kitchen, 8 ceiling lights |
| 003 | 2026-12-19 | [Kitchen](checkpoints/003-kitchen/README.md) | Full kitchen with real fridge, dishwasher and cooker, walk-in storage, broom cupboard, cupboards to the ceiling |
| 004 | 2026-12-19 | [Kitchen refined, ceilings, measurement sheet](checkpoints/004-kitchen-refined/README.md) | Flat hood, ceilings with downlights, centred cooker with oil pull-out, broom cupboard removed, kitchen measurement sheet |

## Going back to a checkpoint

See all checkpoints:

```powershell
git log --oneline
```

Get the Blender file as it was at a checkpoint (replace `<id>` with the id from the list), after closing it in Blender:

```powershell
git restore --source <id> Apartment.blend
```
