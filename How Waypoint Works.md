# How Waypoint Works

A plain-English walkthrough, one step at a time. For the technical details and
measured numbers see `docs/Matching Pipeline.md`.

## What it does

You have a syllabus and some YouTube playlists. For each topic in the syllabus, the
app tells you which video to watch and from which minute to which minute. If none of
your videos teach a topic, it says so (a "gap"), so you know to look elsewhere. It
also puts the topics in a sensible study order and finds where your past exam
questions get answered.

## The steps

### 1. Read the syllabus and make a list of topics

The syllabus is messy text: a PDF, pasted text, or a photo of notes. The app picks
out the topics, like highlighting the important lines. "Deadlocks: detection,
prevention, recovery" becomes three topics. A vague line like "Definition" gets the
heading above it added, so it becomes "Deadlocks: Definition". Every later step
works from this list.

### 2. Read the videos

The app gets each video's captions from YouTube. If YouTube refuses, or the captions
are unreadable, it downloads the audio and a speech model (Whisper) writes the words
on this PC. Each video is then cut into small pieces of about 75 seconds, plus one
piece for the title and description.

### 3. Turn each topic into a clean question

"Deadlocks: Definition" becomes "Deadlocks". Short forms such as "OS" are spelled out
using the course subject.

### 4. Rough search

The app turns the topic and every video piece into numbers that capture meaning, and
compares them. A bonus is added for shared keywords. The best six videos for each
topic go on to the next step.

### 5. Careful check

A second model reads the topic against each of those six videos, using the title and
the three pieces that looked closest. It gives a score. That score is the main
decision: high enough is a match, and if no video is high enough the topic is a gap.
Only those few pieces are read, not the whole transcript.

### 6. Quality adjustment

Video length, views, likes, age and comments give a quality rating. A poor video can
lose up to a quarter of its score.

### 7. Tie-breakers and fixes

- A video whose title names the topic gets a bonus.
- A video that only reads out the course contents does not count as teaching it.
- If a topic's key words never appear in the video, the score drops. This stops "disk
  scheduling" from matching a CPU lecture.

### 8. Put the picks in order

The app follows the syllabus order, but prefers staying in the same video, playlist or
channel so you are not jumping around.

### 9. Find the minutes to watch

It finds where in the video the topic starts and where it stops. If the title is only
about this topic, you watch the whole video.

### 10. Topics that need more than one stretch

For a topic taught in Part 1 and Part 2, or across two playlists, it picks the fewest
stretches that cover it, up to four.

### 11. Use your documents

Past exam questions show which topics come up most. Your notes show what your teacher
stressed. Each past question is also searched like a topic, to find the video moment
that answers it.

### 12. Learn from your feedback

If you mark a video "wrong topic", "irrelevant" or "already known", the app remembers
and adjusts.

## Where it can go wrong

Seen in real tests:

- **A topic worded abstractly.** "Need for normalization": the teacher never says those
  words, he just starts teaching. The app wrongly called it a gap.
- **Different words for the same thing.** "Three-schema architecture" matched a video
  titled "Three Tier Architecture", while the real lecture ("View of Data") never says
  "three schema".
- **Study ranges that start late** inside the right lecture (4 of 15 on the Hindi
  playlist).

Expected, not tested:

- A syllabus line cut in the wrong place.
- Garbled topic names from a blurry photo or handwriting.

Outside the app's control: YouTube refusing caption downloads, YouTube not giving out
watch time.

## The most important problems, ranked

The ranking is my judgement: how much each problem hurts a student, and how often it
was seen. Counts come from the real playlists we checked by hand.

1. **A wrong video picked with confidence (look-alike title).** Worst, because it is
   silent: the student trusts it and watches the wrong thing. Seen: "Three-schema
   architecture" got "Three Tier Architecture" (step 4, 5 and 7). Seen once on the
   English database playlist.
2. **A wrong "no video covers this" (wrong gap).** The student is told to look
   elsewhere for something that is already in the playlist. Seen: "Need for
   normalization" (1 of 21 topics on the Hindi playlist). Cause: step 5 reads only
   four pieces of each video and is picky about wording.
3. **Study ranges that start late.** The right lecture, but the first minutes of the
   topic are missed. The most frequent problem seen: 4 of 15 matches on the Hindi
   playlist (step 9).
4. **Wrong words from listening.** Whisper mishears words ("closer" for "closure"),
   and a misheard lecture can look like it is about something else. One case fixed,
   others possible (step 2). Listening is also slow.
5. **A messy syllabus or a bad scan.** Lines cut in the wrong place, or garbled
   topic names from blurry photos and handwriting (steps 1 and 11). Expected, not
   tested.
6. **Lectures in other languages.** Matching works through English captions or
   Whisper's English translation. A multilingual model that would use other-language
   captions directly is unverified on real videos (step 4).
7. **Small ranking and feedback issues.** Popular is not always good; old videos lose
   points for age; one hasty "irrelevant" click hides a video everywhere (steps 6
   and 12). Minor.
8. **Not fixable here.** YouTube watch time (YouTube does not give it), the YouTube
   API path (no key), the Docker image (never run on this PC), and the look of the
   screens (checked as text, not by eye).

Problems 1, 2 and 3 are all about step 5 and step 9, which is where the language
model idea below would help.

## Idea under discussion: a small local language model as a third opinion

Not built, not tested. Today the careful check (step 5) is picky about wording. The
idea is to ask a small model running on this PC (for example Qwen2.5 3B through
Ollama) only when the rough search and the careful check disagree: "Does this video
really teach this topic? Quote the sentence that shows it." The quote is checked
against the real transcript, so a lazy "yes" is caught. It could rescue wrong gaps
like "Need for normalization", and could be extended to double-check picks backed only
by a similar title. It would need Ollama installed, would be optional, and could not
run in the online demo. It would be tested first on the 60 labelled pairs and the three
real playlists. Whether to give the model the whole transcript or the best 8 to 10
pieces is to be decided by that test.
