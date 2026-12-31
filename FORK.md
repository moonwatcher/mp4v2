# About this fork

This is the mp4v2 that mp4kit, a part of [tubo](https://github.com/moonwatcher/tubo), is built from. The branch is `mp4kit`. It brings together two others:

- [enzo1982/mp4v2](https://github.com/enzo1982/mp4v2) by Robert Kausch, where mp4v2 is maintained.
- [SublerApp/mp4v2](https://github.com/SublerApp/mp4v2) by Damiano Galassi, which adds what Subler needs: HEVC, Dolby Vision, E-AC-3 and more.

Our own changes are on top, one commit each.

## Looking for updates

```
git remote add mp4v2 https://github.com/enzo1982/mp4v2     # once
git remote add subler https://github.com/SublerApp/mp4v2   # once

git fetch mp4v2 && git log --oneline --no-merges mp4kit..mp4v2/main
git fetch subler && git log --oneline --no-merges mp4kit..subler/main
```

## Bringing them in

Merge, do not rebase: mp4kit names the exact commit it is built from, so commits that were pushed have to stay.

```
git merge mp4v2/main
git merge subler/main
```

Then build mp4kit against this folder, before pushing:

```
cmake -S tubo/tools/mp4kit -B build -DFETCHCONTENT_SOURCE_DIR_MP4V2=/path/to/mp4v2
```

When it works, push, and put the new commit in `MP4V2_COMMIT` in mp4kit's `CMakeLists.txt`.
