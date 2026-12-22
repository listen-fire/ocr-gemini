# listen-fire module for Gemini OCR

You connect a listen-fire program to Gemini OCR through this module. This repository is where the module lives: its code is in `modules/ocr-gemini`.

Once the modules list has an entry for Gemini OCR, you add it to a listen-fire project by name.

```
listen-fire add ocr=@lf/gemini
```

`add` finds the module in [the modules list](https://github.com/listen-fire/modules), which records where each module is published and the checksum of every release.

The module may send requests to `generativelanguage.googleapis.com`. This is `lf.reaches` in `modules/ocr-gemini/package.json`.

The module is published as a WebAssembly file to GitHub's container registry, at `ghcr.io/listen-fire/ocr-gemini`. This is `publishTo` in `modules/ocr-gemini/package.json`. To see what a publish would do before anything is published, build the module with `corepack pnpm build:component` in its folder, then run this from the root folder:

```
listen-fire modules publish modules/ocr-gemini --dry-run --to ghcr.io/listen-fire/ocr-gemini
```

The dry run prints the module's name and version, the adapter protocol it needs, the hosts it may send requests to, and the size and checksum of its file. It publishes nothing.

The module fills the host role `ocr`, so it is written `ocr=@lf/gemini` wherever a module's name is typed.

A release becomes addable by name when its line is in the modules list. [CONTRIBUTING.md](CONTRIBUTING.md) says how, and how to fix the module.
