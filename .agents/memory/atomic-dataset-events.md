---
name: Atomic dataset events, tag-chained narratives, cross-file duplication checks
description: Structural rule for writing historical dataset events so a tag/map-filtered timeline reads clearly, plus how to catch cross-file duplicate events.
---

## Atomic events, not multi-year biographies
A single event entry must have one date, one place, one specific happening. Do not compress a person's whole career or a multi-year arc ("X's rise and fall", "X does A, then B, then C over 20 years") into one entry — when the app's map/timeline is filtered by tag or scanned chronologically, a compressed entry reads as an "intriguing header" with no clear what/where, and it breaks "same place"/"same time" map clustering since it can only carry one lat/long and one date.

**How to apply:** When a subject's story spans multiple distinct happenings (e.g. a khan's conversion, a war, then an alliance), split it into one atomic event per happening, each with its own accurate date and coordinates (not a reused placeholder location), and link them with a consistent per-person tag (e.g. "Berke Khan 👑") so the app can surface the full chain. Titles follow "Subject + concrete verb + specific object/place" (e.g. "Хан Узбек обращает Золотую Орду в Ислам"), not a poetic/Werber-style hook. More, shorter atomic events are preferable to fewer compressed ones.

## Multi-actor compound events are also a violation
The "one date, one place, one happening" rule isn't just about one person's multi-year arc — it's equally violated by bundling several different named actors' distinct actions (even if each is brief and they fall within the same few months) into one entry. A crisis with 2-3 clearly separate actors — an invasion, then a rival's opportunistic power grab, then a third party's punitive response — is 2-3 events, not one, even if it reads as a single "story."

**How to apply:** If a draft event's description names more than one independent actor each doing their own distinct thing (not one continuous campaign by a single actor/army), split it into one event per actor's action, each with its own accurate date, even when the actions are causally chained within a short window (e.g. a Mamluk raid, the rival Turkmen coup it triggers, and the overlord's reprisal against both — three atomic events, not one "crisis of year X").

## Cross-file duplicate events
Before finalizing a rewritten or new dataset file, grep sibling dataset files (same region and neighboring era files) for key entity/battle names appearing in your new events (e.g. a battle name, a person's marriage, a treaty). A different file can already have a dedicated event for the same happening — remove the new duplicate and let the existing file's event cover it (other events may still reference it in passing prose without re-listing it as its own entry).

**Why:** caught concretely when adding "Battle of Kulikovo" (8 Sept 1380) as a new event to a Golden Horde file — an identical dedicated event already existed in the neighboring Mongol Empire era file with the same date.

## Cross-topic events scatter far beyond neighboring files
A cross-cutting subject (e.g. "the Crusades") gets its own dedicated events in many unrelated regional files (France, Italy, Anatolia, Mesopotamia, Holy Roman Empire, Iberia, Russia, Britain...), not just the region/era files adjacent to a new dataset about that subject. Grepping only nearby files misses these.

**How to apply:** For a dataset centered on a cross-cutting subject, `grep -rl` the whole `datasets/` tree for the subject's shared tag (e.g. `"Crusade"`) before finalizing, not just sibling region files. When a hit's date/topic matches one of your new events, read both full descriptions before deciding: a brief mention from another state's angle (e.g. Genoa's trade losses at a city's fall) can coexist with your dataset's fuller telling of the same event as long as the user is fine with the overlap — but if asked to dedupe strictly, removing the milestone from the subject's own dedicated file can hollow out that file's founding/ending events, so surface that tradeoff rather than silently deleting core milestones.

## Same multi-year project, different milestone date — still a duplicate
Two different milestones of the same ongoing project/story (e.g. a "draft" announcement and the later "completed" announcement of the same genome-sequencing project) are not automatically two legitimate events just because their dates differ. Caught concretely: biology.json had a 2000 "draft map of the human genome" event that the user deleted because medicine.json already carried the 2003 "Human Genome Project completion" — one home per project/story is enough.

**How to apply:** when a candidate event is really another checkpoint of a story already told elsewhere (same project, same people, same overall arc), don't add it just because the specific date or milestone differs — pick the more significant/foundational milestone as the single home for that story.

## A different achievement by the same person is not automatically a duplicate
The "same project, different milestone" rule above only blocks re-telling the *same* story twice. A genuinely separate achievement by a person already covered in a sibling file is fine to add as its own event, even years apart and even if both won the person a Nobel Prize.

**Why:** confirmed concretely for chemistry.json vs. physics.json: physics.json already has "The Curies and Bémont announce radium" (1898, the discovery/announcement, shared 1903 Physics Nobel), and chemistry.json separately added "Marie Curie isolates pure radium metal" (1910, isolating the element in pure metallic form, 1911 Chemistry Nobel) — different specific happening, different date, different field of achievement, not a re-telling of the 1898 announcement.

**How to apply:** when grepping sibling files turns up the same name, read what the existing entry actually claims before assuming overlap — compare the specific claim (what was done, dated when), not just the person's name or general topic.
