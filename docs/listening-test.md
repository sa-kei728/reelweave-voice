# Listening test of the voice

Make the same sentences on the screen of VOICEVOX, without and with adjustment, and compare them by ear. This shows whether adjusting is worth it, and which adjustments work, before any code is written.

- **Who does it:** the user. They agree to the terms, work on the screen, and judge what is better. If the agent installs VOICEVOX, it gets the user's permission first.
- **What the agent does:** mix the order for listening, and put the results into the table. It does not decide which one is better.
- **Time limit:** 90 minutes in all, without the waiting time of the installation. When the limit is reached, stop even in the middle, and record what there is.

## The sentences

They were written for this test. Do not use sentences of existing works. The contents are examples, and do not describe a real song.

| Number | What it checks | Where to listen carefully |
|---|---|---|
| 1 | Readings of terms and numbers | 「DDR」, 「1秒」, 「何回」 |
| 2 | Accent | 「矢印」, 「上の印」, 「重なった」 |
| 3 | Pauses | After 「準備運動です」, and after 「忙しくなるのは」 |
| 4 | Intonation and feeling | Whether it sounds like a surprised question |

```text
DDRは、1秒に何回も、足で矢印を踏むゲームです。
画面の下から矢印が上がってきて、上の印に重なった瞬間に踏みます。
ここまでは準備運動です。本当に忙しくなるのは、このあとの10秒です。
え、今の、全部踏んだの？
```

## Steps

1. **Prepare (10 minutes):** if VOICEVOX is not installed, install it from the official site. If terms appear at the first start, read them and decide whether to agree. Look up its version in 「ヘルプ」 (help) on the screen or in the name of the downloaded file, and record it. Put the four sentences above into a text file, and load it.
2. **Choose a voice (10 minutes):** play only sentence 2 with each candidate, without adjustment, and choose one. The candidates are in [the table of the README](../README.md#the-voice-characters).
3. **Make the audio without adjustment (5 minutes):** export the four sentences with the chosen voice, and change nothing.
4. **Make the audio with adjustment (up to 10 minutes for a sentence, 40 in all):** correct the reading, the accent, the pauses, the speed, and the intonation, in this order. Do not change the volume, because louder audio tends to sound better. After the export, record the minutes it took.
5. **Mix the order:** for each sentence, the agent copies the two files under the names `A` and `B`. It does not tell which one is adjusted until the judgment is done.
6. **Take a break:** wait for more than 15 minutes, because right after adjusting you are used to the difference. This time does not count towards the limit.
7. **Listen (15 minutes):** on the device that you usually watch videos on, and at the same volume, listen to `A` and `B` of each sentence twice. Fill in the table.
8. **Check the answers (10 minutes):** see which one was adjusted, and apply the table of decisions below.

## Table for the record

Write the results into a comment of the issue of the listening test.

| Item | Record |
|---|---|
| Date | |
| Version of VOICEVOX | |
| Chosen voice and style | |
| Device used for listening | |
| Time it took in all | |

| Sentence | Easier to listen to (A / B / same) | Reason | Good enough for a video as it is (A / B) | Which one is adjusted | Minutes for adjusting | What was changed |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |

Under "What was changed", write which of the reading, the accent, the pauses, the speed, and the intonation were changed, and their values.

## Decisions from the results

| Result | What to do next |
|---|---|
| The adjusted audio is easier to listen to in three or more sentences | Adjusting is worth it. Write the requirements, starting from the adjustments that worked |
| The adjusted audio is easier to listen to in only one or two sentences | Keep only the adjustments that worked in those sentences |
| The adjusted audio was chosen in no sentence | Only correct the readings, and drop the other adjustments |
| In two or more sentences, even the adjusted audio is not good enough for a video | Open an issue to try other engines, starting with AivisSpeech |

With one voice and four sentences, the result is only a rough idea. The user makes the final decision.

## Where the files go

- Keep the audio files and the project file of VOICEVOX in a folder outside this repository. Put them neither into the repository nor into an issue.
- The project file keeps the results of the adjustment, so do not delete it.
- When the audio is used in a video, write the credit as [the terms](../README.md#terms-of-voicevox) say.
