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

The voice and its length for each sentence. Only the speed and the pause between sentences change automatically. A person can set the rest, and can compare the result with the voice without tuning. The [requirements](docs/requirements.md) have the details, and what to check with the sample made by hand.

## Not in scope

- Building an engine for speech synthesis.
- Rewriting the text.

## Not decided yet

| To decide | How to decide it |
|---|---|
| Values of the tuning that suit Japanese | Start from the provisional values in the [requirements](docs/requirements.md), and decide with the sample made by hand. The [survey of papers](https://github.com/sa-kei728/reelweave-research/blob/main/knowledge/voicevox-comfort.md) (in Japanese) is a guide |
| Engines other than VOICEVOX | The listening test had no sentence that a video could not use, so go on with VOICEVOX. If the sample has one, try AivisSpeech first |

## Rules for a wrapper

The original tool: VOICEVOX

- Do not build again what the original tool has. Add only the decisions about how to adjust it, and the conversion to the data that is passed on.
- Keep a way to hand settings to the original tool as they are.
- Record the version in use, and make it possible to replace the tool with another one.
- Check the terms and the license of the original tool before using it, and write them [below](#terms-of-voicevox).

## Terms of VOICEVOX

Checked in the official documents on 2026-12-30. Terms can change, so read them again before a video is published.

VOICEVOX has two kinds of terms: those of the software, and those of each voice character. The owners of the rights are different, so follow both.

### The software

| Item | Condition | Source |
|---|---|---|
| Use | Commercial and non-commercial use are both allowed | [Terms](https://voicevox.hiroshiba.jp/term/) |
| Credit | A credit has to show that VOICEVOX was used. For a video, write it in the description or in the video | [Terms](https://voicevox.hiroshiba.jp/term/), [Q&A](https://voicevox.hiroshiba.jp/qa/) |
| Audio that was made | Follow the terms of each voice character. When you allow other people to use the audio, make them follow the same conditions | [Terms](https://voicevox.hiroshiba.jp/term/) |
| Not allowed | Giving out all or part of the software without permission. Decompiling or reverse engineering, and publishing how to do it. Harming the makers or other people. Anything against public order and morals | [Terms](https://voicevox.hiroshiba.jp/term/) |
| Published source code | Choose between LGPL v3 and another license that does not require publishing source code. It matters when the code is taken in or changed, and not when VOICEVOX is only used from its screen | [Editor](https://github.com/VOICEVOX/voicevox), [engine](https://github.com/VOICEVOX/voicevox_engine) |

This repository contains neither the software of VOICEVOX nor the data of its voices. The person who uses it installs VOICEVOX from the official site.

### The voice characters

Only the candidates for the listening test were checked. Before another voice is used, read its terms and add it to this table.

| Voice | Use | Credit | Main things not allowed | Source |
|---|---|---|---|---|
| Zundamon (ずんだもん), Shikoku Metan (四国めたん), Kyushu Sora (九州そら) | Commercial and non-commercial use are both allowed | One for each voice, such as `VOICEVOX:ずんだもん` | Anything against public order and morals. Political or religious activity. The aim of criticizing or supporting a certain person or group. Content that misleads on purpose | [Terms of the voices](https://zunko.jp/con_ongen_kiyaku.html) |
| Kasukabe Tsumugi (春日部つむぎ) | Commercial and non-commercial use are both allowed | `VOICEVOX:春日部つむぎ` | Defamation. Offending other people or violating their rights. Anything related to a certain ideology or group. Giving out copies, and claiming the voice as your own work | [Terms](https://tsumugi-official.studio.site/rule) |

These are the conditions of the voices only. The pictures of the characters have other terms.

### What the terms do not settle

- Whether posting to a video site counts as "allowing other people to use the audio" in the terms of the software. We write the credit in the description, and do not give out the audio alone.
- Whether a video that presents a game in a good light counts as "the aim of supporting a certain group" or "related to a certain group".
- Whether handing over only the audio files counts as "giving out copies" of Kasukabe Tsumugi. We do not put audio files in this repository either.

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

- [Listening test of the voice](docs/listening-test.md)
- [Development tools](docs/tools.md)
- [Agent harness](docs/harness.md)
- [Rules of development and maintenance](docs/rules.md)
- [Security policy](SECURITY.md)

## License and rights

The license is not decided yet. You may read the contents, but reuse is not permitted.

The names of other products and services written here, and the rights to them, belong to their respective owners. This project is unofficial, and has no connection with any of them.
