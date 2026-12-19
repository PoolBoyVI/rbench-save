# rbench benchmark save

One save for [rbench](https://github.com/PoolBoyVI/rbench), the runner benchmark: a manual save from which the
game loads into the open world, so that a benchmark flight can start without playing the opening first.

rbench downloads `benchmark-save-1.zip` when you choose "Use the ready-made save" in its setup, checks it against
the hash it was built with, and keeps its own copy. You can also bring it in by hand: clone or download this
repository and pick its folder with "Import a save from a folder".

| File | What it is |
| --- | --- |
| `benchmark-save-1.zip` | the save, as rbench downloads it: `save.json` and the `7952987A` folder |
| `7952987A/` | the same save, unpacked: one manual slot and the player record |
| `save.json` | the slot, its date, and the size and SHA-256 of every file; `tree_sha256` is the value rbench records for a run that starts from this save |

The folder names inside `7952987A/saves/` are the title's own fixed ids, the same on every PC. The save holds a
game's progress and nothing of a person: no name, account or path.

A save is the game's data, written by the game. It is here so that results from different PCs start from the same
place; it is not part of rbench's source and is not covered by rbench's licence.
