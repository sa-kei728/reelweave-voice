# reelweave-voice

[日本語](README.ja.md)

Tuning of the voice. It turns a script into a voice that is easy to listen to as Japanese.

> This is a rough draft of the requirements. There is no code yet. The overall structure is in [reelweave](https://github.com/sa-kei728/reelweave).

- **How it is built:** a wrapper of VOICEVOX
- **Use on its own:** to hand over text and get only the tuned voice.

## Data passed on

- **Takes:** the script, the terms and readings, and the settings of the voice
- **Gives:** the voice (number of the sentence, audio file, real length, and the values used for the tuning)

It also runs with only the script: the terms and readings and the settings of the voice may be missing. A person writes the settings of the voice, and they belong to the speaker of the script with the same name. The form of all this data is decided in [core](https://github.com/sa-kei728/reelweave-core/blob/main/docs/data.md), in Japanese.

## Required (rough draft)

1. Return the voice and its length for a text.
2. Make readings, accents, pauses, and intonation adjustable.
3. Make it possible to compare the same sentence with and without tuning.

## Not in scope

- Building an engine for speech synthesis.
- Rewriting the text.

## Not decided yet

| To decide | How to decide it |
|---|---|
| Values of the tuning that suit Japanese | The research "Tuning of synthetic Japanese speech" |
| Engines other than VOICEVOX | Decide after comparing them by ear |

## Rules for a wrapper

The original tool: VOICEVOX

- Do not build again what the original tool has. Add only the decisions about how to adjust it, and the conversion to the data that is passed on.
- Keep a way to hand settings to the original tool as they are.
- Record the version in use, and make it possible to replace the tool with another one.
- Check the terms and the license of the original tool before using it, and write them here. This has not been checked yet.

## Rules to keep

- Depend only on `reelweave-core`. Do not load other features or the settings of the whole.
- Take files in and give files out, so that it also runs on its own.
- Make the tests pass with short footage of both DDR and Pokémon.

## Development

```sh
python3 scripts/check_docs.py
```

Instructions for coding agents are in [AGENTS.md](AGENTS.md).

## Documentation

- [Development tools](docs/tools.md)
- [Agent harness](docs/harness.md)
- [Rules of development and maintenance](docs/rules.md)
- [Security policy](SECURITY.md)

## License and rights

The license is not decided yet. You may read the contents, but reuse is not permitted.

The names of other products and services written here, and the rights to them, belong to their respective owners. This project is unofficial, and has no connection with any of them.
