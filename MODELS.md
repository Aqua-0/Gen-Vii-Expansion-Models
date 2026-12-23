# Editing models

Find a Pokémon in [groups.csv](groups.csv). The first folder is its four-digit species ID. The second is a model group number, which can differ from the form ID. Hisuian Sneasel has two groups, 0215/02 and 0215/03, for its gender variants.

| File prefix | What to edit |
|---|---|
| 01 | Model |
| 02 and 03 | Normal and shiny textures |
| 04 | Extra textures |
| 05 through 08 | Four motion bundles |
| 09 | Metadata |

The files are decompressed PC bundles. Keep their names. The Source template uses index.bin to put the groups in game order. Its complete build reads these folders, then fills in the other groups from a clean game dump.

To replace an existing retail bundle, use the matching folder and file name under overrides. For example, overrides/0172/00/01-model.pc replaces Pichu's model. The full group list is in data/models/groups.csv in Source. Delete an override to use the retail file again.

If you downloaded this repository separately, point the Source builder at this folder with --expansion-models.
