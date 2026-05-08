# AGENTS.md

This is the user's personal Rime configuration directory. The active daily setup is full-pinyin `rime_ice` with Squirrel on macOS. Keep this file short and operational: it is for AI agents that need to read, edit, or reorganize this repo safely.

## Current Layout

- Root contains Rime files that must be discoverable by name: schemas, dictionaries, `default.yaml`, `custom_phrase.txt`, `symbols_v.yaml`, and Squirrel symlinks.
- `squirrel.yaml` is a symlink to `platforms/macos/squirrel.yaml`.
- `squirrel.custom.yaml` is a symlink to `platforms/macos/squirrel.custom.yaml`.
- `platforms/` stores platform-specific frontend configuration and references.
- `optional/` stores inactive optional templates and schemas.
- `docs/` stores human-facing notes.
- `build/`, `rime_ice.userdb/`, `installation.yaml`, `user.yaml`, and `.DS_Store` files are local/generated and ignored by Git.

## Active Rime Chain

- `default.yaml` enables only `rime_ice`.
- `rime_ice.schema.yaml` depends on `melt_eng` and `radical_pinyin`.
- `rime_ice.dict.yaml` imports Chinese dictionaries from `cn_dicts/`.
- `melt_eng.dict.yaml` imports English dictionaries from `en_dicts/`.
- `custom_phrase.txt` is the user's manually maintained personal phrase table.
- `symbols_v.yaml` is the active `v`-mode symbol table.
- `opencc/emoji.json` and `opencc/emoji.txt` support emoji conversion.
- `lua/` contains translators and filters used by the active schema.

## Important Files

- `default.yaml`: global Rime behavior, candidate count, schema list, switcher, punctuation, and key bindings.
- `rime_ice.schema.yaml`: main full-pinyin input behavior and Lua/filter pipeline.
- `rime_ice.dict.yaml`: Chinese dictionary import list.
- `melt_eng.schema.yaml` / `melt_eng.dict.yaml`: English and mixed input support.
- `radical_pinyin.schema.yaml` / `radical_pinyin.dict.yaml`: radical/component lookup support.
- `custom_phrase.txt`: best place for user-added personal words and short codes.
- `platforms/macos/squirrel.yaml`: macOS Squirrel frontend configuration.
- `platforms/macos/squirrel.custom.yaml`: macOS Squirrel local theme patch.
- `platforms/windows/weasel.yaml`: Windows Weasel frontend configuration.
- `platforms/linux/README.md`: placeholder for future Linux frontend notes.

## Editing Rules

- Prefer editing the active root files or symlink targets, not generated files.
- For personal words, edit `custom_phrase.txt`; keep fields tab-separated: `phrase<Tab>code<Tab>weight`.
- Do not put comments below the marker line in `custom_phrase.txt`.
- For macOS UI changes, edit `squirrel.yaml` / `squirrel.custom.yaml` or their real files under `platforms/macos/`.
- For Windows UI changes, edit `platforms/windows/weasel.yaml`.
- Do not manually edit `build/` or `rime_ice.userdb/`.
- Do not commit `installation.yaml`, `user.yaml`, `.DS_Store`, `build/`, or `*.userdb/`.
- Keep YAML indentation at two spaces and preserve Rime keys such as `__include`, `__append`, and paths like `default:/punctuator`.

## Optional Files

The files in `optional/` are intentionally not active:

- `optional/t9.schema.yaml`: nine-key/T9 schema.
- `optional/key_bindings.yaml`: key binding presets.
- `optional/punctuation.yaml`: punctuation preset.
- `optional/pinyin.yaml`: pinyin rule presets.
- `optional/symbols.yaml`: original symbol table.
- `optional/symbols_caps_v.yaml`: uppercase V symbol table, mainly useful for double-pinyin conflict avoidance.

If an optional file must become active, move it back to the root and update references deliberately.

## Validation

Use YAML parsing for a quick syntax check:

```sh
ruby -e 'require "yaml"; Dir["**/*.{yaml,yml}"].reject{|f| f.start_with?("build/")}.each{|f| YAML.load_file(f) }'
```

Deploy Squirrel on macOS after Rime config changes:

```sh
"/Library/Input Methods/Squirrel.app/Contents/MacOS/Squirrel" --deploy
```

Reload Squirrel for lighter frontend changes:

```sh
"/Library/Input Methods/Squirrel.app/Contents/MacOS/Squirrel" --reload
```

## Safe Mental Model

- Root files are the active Rime source.
- `platforms/` is platform-specific backup/configuration.
- `optional/` is inactive reference material.
- `docs/` is documentation.
- Git should track source configuration, not local runtime state.
