# JKX gameplay sourcemap

This repository holds the four-variant gameplay responsibility register for [JKX](https://github.com/mrnuku/jkx). It begins with a complete schema 5 snapshot. Previous Git revisions of the register remain in the maintainer’s local archive.

For the matching tools, check out JKX and run the following from the game repository.

```sh
git submodule update --init -- tools/jkx/sourcemap
python tools/jkx/sourcemap_commits.py --check
```

See the [dashboard](https://github.com/mrnuku/jkx/blob/main/docs/dev/jkx-sourcemap.md) and [contribution workflow](https://github.com/mrnuku/jkx/blob/main/docs/dev/jkx-sourcemap-qualification.md#register-checkout-and-publication). Use the store in JKX to edit by responsibility ID. It preserves the global order and splits growing files automatically at 20 MiB. Keep LF line endings for byte limits.

Each row of `legacy-commits.tsv` maps an original JKX commit to its rewritten counterpart. It applies only to JKX history. The register retains original evidence and external reference IDs.
