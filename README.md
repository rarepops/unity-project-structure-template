# unity-project-structure-template

A starter folder layout for new Unity projects — a consistent place for
everything, set up so the empty folders survive in git from day one. Drop it into
a fresh project (or clone it as the starting point) and start filling in the
folders.

## How it works

Git doesn't track empty directories, so each folder holds a single
`delete_me.txt` placeholder:

> *Delete this file once at least another file is added to this folder.*

Once a folder has real content, its placeholder can go. The repo also ships a
Unity-tuned [`.gitignore`](.gitignore) (ignoring `Library/`, `Temp/`, build
output, IDE files, etc.) and a [`.gitattributes`](.gitattributes) with the usual
Unity YAML-merge and Git LFS routing rules.

## Layout

```
Assets/
  Editor/                     # editor-only scripts
  Editor Default Resources/   # EditorGUIUtility.Load resources
  Gizmos/                     # gizmo icons
  Plugins/                    # native / third-party plugins
  Resources/
    Animator/  Materials/  Models/  Prefabs/  Shaders/
    Audio/  ( Ambient/  Music/  SFX/  Voices/ )
    Textures/ ( Skyboxes/  Sprites/ )
  Scenes/
  Scripts/
    Scriptable Objects/
  Standard Assets/
  Streaming Assets/
  Readme.txt
```

## Using it

Copy the `Assets/` tree (and the `.gitignore` / `.gitattributes`) into a new
Unity project, or initialise a new project from this repo. Delete each
`delete_me.txt` as you add real assets to that folder.

## License

Copyright © 2018–2026 Rares-Sebastian Popa.

Licensed under the [PolyForm Strict License 1.0.0](LICENSE.md) — you may read and
run the software for noncommercial purposes, but may not distribute it or
distribute modified versions. See [LICENSE.md](LICENSE.md) for the full terms.
