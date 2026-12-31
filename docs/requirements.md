# Requirements (rough draft)

[日本語](ja/requirements.md)

A rough draft written from the results of the listening test. The owner of the repository accepted it on 2026-12-30 ([D-12](decisions/D-12.md), in Japanese), and the accents in REQ-007 on 2026-12-31. [Decided] is what the owner of the repository decided, [result] is what the listening test showed, [research] is what the survey of papers showed, and [guess] is what nobody has checked yet. Only the draft was accepted: guesses and provisional numbers are not known to be right until the sample made by hand has checked them. No code is written until the owner has seen the sample made by hand and decided to go on ([D-2 of reelweave-core](https://github.com/sa-kei728/reelweave-core/blob/main/docs/decisions/D-2.md), in Japanese).

## Concept

| No. | Point | Answer for now |
|---|---|---|
| 1 | People | [Guess] Somebody who makes videos out of recordings uses it. The people who watch the video hear the voice. [Decided] At first, these are people who do not play DDR |
| 2 | Value | [Result] The voice is easier to listen to than with the defaults of VOICEVOX. [Guess] Nobody has to correct each sentence by hand |
| 3 | Good and bad | [Result] Good: sentences 1, 2, and 4 with only the speed changed, and sentence 3 with longer pauses too. Bad: sentence 4 with shorter pauses and stronger intonation |
| 4 | Field | [Guess] Easy to listen to as Japanese, at a speed that suits a short video |
| 5 | Material | There is no script yet. Only four sentences written for this purpose were checked |
| 6 | Judge | [Decided] The owner of the repository listens and decides |
| 7 | Largest risk | [Guess] One value for the speed is enough, and this part is hardly needed. The number of sentences corrected by hand, counted while the sample is made, shows it |

## What the listening test showed

One voice, Zundamon (normal), four sentences, and one listener: this is only an indication. The sentences and the values are in the [issue of the listening test](https://github.com/sa-kei728/reelweave-voice/issues/9), in Japanese.

| Sentence | Defaults against all of the tuning | Only the speed against all of the tuning |
|---|---|---|
| 1 | All of the tuning is better | The same |
| 2 | All of the tuning is better | The same |
| 3 | All of the tuning is better | All of the tuning is better |
| 4 | All of the tuning is better | Only the speed is better |

- For three of the four sentences, the speed was enough.
- [Guess] What helped in sentence 3 is the pause where one sentence ends and the next begins. Only sentence 3 has a "。" in the middle. The accents and the intonation were changed at the same time, so this is not checked yet.
- Sentence 4 became harder to listen to with shorter pauses, stronger intonation, and a rising end. Which of them caused it is not known.

## What the survey of papers showed

These are the conclusions of the [survey](https://github.com/sa-kei728/reelweave-research/blob/main/knowledge/voicevox-comfort.md) in `reelweave-research` (in Japanese) that matter for the requirements. It found no paper that measured directly how pleasant synthetic Japanese speech is, and no listening experiment with the voices of VOICEVOX. The conclusions are carried over from papers that measured other things, such as naturalness, so listening decides in the end.

| Item | What the papers say | Effect on the requirements |
|---|---|---|
| Speed | Around 8 morae per second, without the pauses, is natural. 7 and 9 were not tested | The 1.2 of REQ-003 is around this speed. No change |
| Accents and the boundaries of phrases | Speech sounds more natural when mistakes are corrected | A person can still set them (REQ-006). The accents written in the terms and readings are used too (REQ-007) |
| Length of pauses | The effect is small unless the length is extreme | REQ-004 stays a "should", and the sample checks it |
| Intonation, pitch, and the length of each sound | No good value can be chosen | Keep the defaults (REQ-005) |

For the four sentences of the listening test (123 morae in total), Zundamon (normal) speaks about 7.0 morae per second with the defaults, and about 8.4 with a speed of 1.2. A speed of about 1.15 gives 8. This was calculated from the lengths of the sounds that VOICEVOX 0.26.3 gave, without the pauses and the silence at both ends. The sentences differ a lot: from 5.5 to 7.3 with the defaults.

## Requirements

A number marked "provisional" was chosen with few sentences. The script of the sample decides it.

| ID | Requirement | Reason | Priority |
|---|---|---|---|
| REQ-001 | For each sentence of the script, give an audio file with the number of the sentence and the real length | The subtitles and the picture follow the length of the voice | Must |
| REQ-002 | Use one speed for each speaker, for all sentences | [Result] It helped most. [Guess] It is enough without a value for each sentence. The listening test used 1.15 for sentence 3, and 1.2 for the others | Must |
| REQ-003 | When the settings of the voice have no speed, use 1.2 (provisional) for Zundamon (normal), and the default of VOICEVOX for other voices | Zundamon speaks rather slowly by default. [Research] 1.2 is about 8.4 morae per second, around the speed that is said to be natural | Must |
| REQ-004 | When "。", "！", or "？" stands in the middle of one numbered sentence, make the pause after it 0.75 s (provisional, before it is divided by the speed) | [Guess] It is why sentence 3 became easier to listen to. [Research] The length of pauses has a small effect, so the sample checks it | Should |
| REQ-005 | When a person says nothing else, change nothing from the defaults of VOICEVOX but the readings, the speed, and the pause between sentences | [Result] Sentence 4 became harder to listen to with more tuning. [Research] The papers give no good value for intonation and pitch | Must |
| REQ-006 | A person can set the reading, accents, pauses, speed, and intonation of each sentence | A person corrects the sentences that the automatic values do not suit | Must |
| REQ-007 | When terms and readings are given, speak with these readings. When an accent is written too, speak with this accent. What a person sets for one sentence (REQ-006) comes first | Terms of games are easily read wrongly. [Research] Speech sounds more natural when mistakes in accents are corrected | Must |
| REQ-008 | On request, also make the same sentence without tuning | Whether the tuning helps can be compared by ear at any time | Must |
| REQ-009 | Give every audio file the voice, the values of the tuning, and the version of VOICEVOX that were used | The same voice can be made again later | Must |
| REQ-010 | When the audio of a sentence cannot be made, say the number of the sentence and the reason | Otherwise the video is made with a part of the voice missing | Must |
| REQ-011 | When there are no settings of the voice, use Zundamon (normal) | [Decided] Zundamon is used for now. It runs with only the script | Must |
| REQ-012 | Settings of VOICEVOX can be handed over as they are | Settings that this part does not know can be used too | Should |

- Accents, intonation, and a rising end are not corrected automatically. The listening test gave no result that shows that correcting them helps. An accent written in the terms and readings counts as set by a person. When none is written, VOICEVOX decides it.
- The items of the data that is passed on follow the [shape of the data](https://github.com/sa-kei728/reelweave-core/blob/main/docs/data.md) in `reelweave-core`, in Japanese.

## What to check with the sample made by hand

| To check | What to look at | What the result decides |
|---|---|---|
| 1. For how many sentences is the speed enough? | The number of sentences corrected by hand, and of all sentences | Whether to build this part |
| 2. Is a speed of 1.2 for all sentences too fast when listening for longer? | The impression after listening to the whole 60 to 90 s. If it is too fast, compare it with about 1.15, which gives 8 morae per second | The value of REQ-003, and whether the one value of REQ-002 is enough |
| 3. Does the pause between sentences alone make it easier to listen to? | A comparison of only the speed with the speed and the pause | Whether REQ-004 becomes a must or is dropped |
| 4. What was corrected by hand? | The numbers for readings, accents, pauses, and intonation | Which tuning becomes automatic, and the form of REQ-006 |

## Not decided yet

| To decide | How to decide it |
|---|---|
| The provisional numbers | Results 2 and 3 of the sample |
| The speed of voices other than Zundamon (normal) | When a second voice is used. Measure its speed without the pauses, and compare by ear the value that gives around 8 morae per second with the default |
| Where and how a person writes what they set | When the first two parts are connected. If the shape of the data changes, open an issue in core |
| Which one gives way when the voice is longer than the scene | It is among the open points of core. Count it in the sample |
| Whether the feeling in the script is used for the voice | Look at the sentences corrected by hand in the sample |

## Indicators (2026-12-31)

These numbers are only about the writing, and do not prove that the requirements are right. No feature exists yet, so acceptance conditions and tests were not counted.

| Indicator | Count |
|---|---|
| Settled points of the seven of the concept | 1 (the judge). Points 1 and 3 are settled in part |
| Requirements with a reason | 12 / 12 |
| Requirements with one demand | 12 / 12 |
| Requirements that can pass or fail | 12 / 12 |
| Provisional numbers that say how they are decided | 2 / 2 |
| The nine quality characteristics, and the table of what goes wrong | Not counted. To be done after the first feature is chosen |
| Open contradictions | 0. Compared with the README, and the shape of the data in core |
