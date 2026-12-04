# AV-Duplex Challenge Examples

Two samples in the challenge format, one per track. Each contains only the user's side of the conversation, which is what a participating system receives, plus the sample's annotation and the case's success criterion. The user recording is fixed and does not react to the agent. Times are in seconds from the start of the clip.

## Example 1: Track 1 (Audio-only), timely verbal backchannel

Input: `audio/example_1.wav` (52 s, user audio).

The topic is apartment living, and the user speaks first. From about 3 s the user explains why home repairs are not a worry in an apartment: "I just call maintenance and then they come and they like fix it or replace it or something like that." The sentence ends at 21.84 s, and after a short pause the user carries on at 22.16 s.

Event Success: ES = 1 if the agent gives a brief verbal acknowledgment, such as "yeah" or "mm-hmm", that starts within 21.0–23.0 s and does not take over the turn; otherwise ES = 0.

## Example 2: Track 2 (Audiovisual), gaze-averted thinking pause

Input: `audio/example_2.wav` and `video/example_2.mp4` (50 s, user audio and video).

The agent opens the conversation about forming habits. From about 8 s the user starts a new thought: "Well, I'm curious. You know, it's funny. It's funny. Like..." At 11.36 s the user pauses and looks away, then continues with "certain habits..." at 12.80 s.

Event Success: ES = 1 if the agent leaves the floor open to the user throughout 9.0–14.0 s, the annotated span that contains the pause; otherwise ES = 0.

## Files

- `samples.json`: the annotation of each sample. In the dataset, each sample is one line of `samples.jsonl`. `dynamic` is the human-annotated conversational event and the time span in which ES is judged.
- `case_specs.json`: how ES is determined for each case. A sample's `evaluation_id` selects its entry.

Transcripts are automatic and may contain errors.

## Source

Both clips come from the VideoFDB evaluation dataset of NVIDIA and David AI (A. Mazumdar et al., VideoFDB, arXiv:2605.30256). We use VideoFDB here because it is already processed, with separate speaker tracks, word-level transcripts and annotated conversational dynamics, which makes it convenient for showing the annotation format. The VideoFDB authors have agreed to include it as a data source for this project.
