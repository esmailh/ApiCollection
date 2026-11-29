# HTTPie Git Sync repository

This repository is maintained by the HTTPie Git Sync extension.

- `data/` holds the synchronized HTTPie data, one JSON file per object.
- `conflicts/` keeps remote versions that could not be merged automatically.
- `manifest.json` describes the format and schema version.

Files can be read and edited by hand. Commit and push edits from HTTPie
("Sync now") so that the application merges them with local data.
