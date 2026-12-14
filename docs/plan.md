Here's the whole system explained in words, stage by stage.

## The big idea

Instead of sending a whole video to one AI model and hoping it remembers everything, the system works like a careful human investigator. First it watches the footage once and writes detailed notes: who appeared, when, what they looked like, what their plate said, and how sure it is about each note. After that, every question is answered from those notes, and the system goes back to the actual footage only when a question needs it. Because the notes are stored in a database, nothing is forgotten, however long the video is.

The system has two stages. Stage 1 (indexing) runs once per video and is the heavy GPU work. Stage 2 (question answering) runs every time someone asks a question and is light and fast.

## Stage 1: Indexing the video

**Step 1: Reading the footage.**
The CCTV video is split into frames at around 10 frames per second. CCTV usually records at 25–30 fps, but consecutive frames are nearly identical, so 10 fps keeps all the useful information at a third of the cost. Importantly, the frames are kept at **full resolution**. Nothing is shrunk at this stage, because a number plate that's 40 pixels wide in the original might be only 8 pixels after shrinking, and then it's lost for good.

**Step 2: Detecting and tracking objects.**
A detection model (the UVH-26 YOLO model from IISc, trained on Indian CCTV images) looks at each frame and draws boxes around every vehicle and person, labelling them as car, two-wheeler, auto-rickshaw, bus, pedestrian and so on. A tracker (BoT-SORT) then links these boxes across frames, so the same auto-rickshaw gets the same ID, say "track 14", from the moment it enters until it leaves. This is what gives the system memory of individuals over time.

For each track, the system records the class of object, its dominant colour, the time it entered and left, which zone of the frame it passed through (for example "left lane" or "near the gate"), and its path of movement.

**Step 3: Reading number plates.**
For every vehicle track, a small plate-detection model finds the plate area, and the system **cuts that area out of the original full-resolution frame**. That crop goes to an OCR model fine-tuned on Indian plates, since generic OCR struggles with Indian fonts, two-line plates and hand-painted lettering.

The system doesn't trust a single frame. It reads the plate from the 5 or so clearest frames in the track (largest and sharpest) and takes a vote, character by character. If four readings say "TN 09 AB 1234" and one says "TN 09 A8 1234", the majority wins. This alone fixes many errors caused by blur and glare.

If the plate is too small, blurred or blocked in every frame, the system **doesn't guess**. It marks the plate as unreadable and records why.

**Step 4: Describing the scene.**
Every few seconds, a small vision-language model (around 3 billion parameters, like Qwen2.5-VL-3B) looks at a keyframe and writes a short description: the weather, lighting, how crowded the road is, and anything notable like a crowd gathering or a vehicle stopped in an odd place. These descriptions are stored with their timestamps. This covers the "other scenic things" from your original idea.

**Step 5: Scoring uncertainty.**
This is the part that makes your project different. For every fact the system stored, it calculates how much to trust it, using measurable evidence rather than the AI's own opinion:
- OCR confidence for the plate reading, and how much the votes agreed
- Whether the track was interrupted, for example a person disappearing behind a bus and reappearing under a new ID
- How big the object was in the frame, since tiny objects mean unreliable details
- How dark or blurry the frame was
- Whether the detector itself was unsure

These signals are combined into one confidence score per fact, using a simple model like logistic regression. It's **calibrated**: you check on test clips that "80% confident" really means right about 80% of the time. Anything below a threshold is flagged, with the time window and the reason, for example "12:04–12:31, identity uncertain, track broken by occlusion".

**Step 6: Saving everything to the event store.**
All of this goes into a structured table, the event store. Each row is one object or event, with its ID, type, colour, plate, plate confidence, entry and exit times, zone, flags and links to the saved image crops. Scene descriptions are stored alongside with their timestamps. Once this exists, the heavy GPU work is done, and every later question costs almost nothing.

## Stage 2: Answering questions

**Step 7: Understanding the question.**
When the user types a question, an LLM (the "planner") first works out what kind of question it is:
- A **fact or counting question**, such as "how many two-wheelers went left between 2:00 and 5:00?" or "when did the white car with plate ending 1234 leave?", which can be answered straight from the event store.
- A **visual or scene question**, such as "was it raining when the bus stopped?" or "what was the man near the gate doing?", which needs another look at the footage.
- A **combined question** that needs both.

**Step 8a: Querying the event store.**
For fact questions, the planner turns the question into a database query. The answer comes from exact data, so counts are correct and times are precise. A language model can't miscount, because it never does the counting; the database does.

**Step 8b: Looking again at the right clip.**
For visual questions, the system uses the event store to find *which* few seconds of footage matter, and sends only that short clip to the vision-language model. The model never has to process the whole video, only a focused window, which is where small models do well.

**Step 9: Reasoning and checking flags.**
A reasoning LLM collects the results from 8a and 8b and writes the final answer. Because this step works on clean text facts rather than raw video, it can be a stronger model (Gemini or Claude through an API) without much cost, which handles multi-step questions. It also reads the uncertainty flags: if the answer relies on a fact marked uncertain, it says so instead of presenting it as certain.

**Step 10: Presenting the answer with evidence.**
The user gets three things:
1. **The answer** in plain language.
2. **The evidence**: timestamps and image crops for every claim, so an investigator can verify it in seconds instead of trusting the AI blindly.
3. **The review list**: every time window the system couldn't resolve, with the reason. This tells the human exactly which few minutes to watch, instead of the whole footage.

## Why this design and not one big model

Each design choice answers a specific weakness of the "one model watches everything" approach:
- **Small details get lost when video is shrunk.** Here, plates are read from full-resolution crops with voting across frames.
- **Models forget across long videos.** Here, memory lives in a database, so length doesn't matter.
- **Small models can't reason deeply.** Here, the small model only *sees*; a stronger model *thinks*, using facts instead of pixels.
- **Models are confidently wrong.** Here, confidence comes from measurable evidence and is calibrated, and uncertain parts go to a human.

## How you'll prove it works

You'll test it on your own Chennai clips plus the IITH accident clips, using a few hundred hand-checked question-answer pairs. Compare three things: **Gemini given the raw clip**, a **small VLM alone**, and **your pipeline**. Measure:
- Accuracy by question type (counting, timing, plates, scene, reasoning)
- Whether the flagged windows really are where errors happen (calibration)
- How many minutes of footage a human still needs to watch compared with the full video

If the pipeline wins on counting, timing and plates, and its flags point at the real problem areas, the project has proved its claim.

# Intended use case (investigation scenario)

A house CCTV faces the roadside. A theft happened, and the police want evidence. They take 24 hours of footage and feed it to our system. The system goes through it, and they ask for details. They have specific suspects and check details about each one to confirm whether they were involved. None of the suspects match, so they ask for abnormal activities. The system finds and describes them. They ask for the specific footage, the system retrieves it, and they solve the case.

## Corrections to how it actually works

1. **Feeding in 24h of footage**: index once, and every later question is fast.
   - Night: home CCTV switches to black-and-white IR. Colour becomes unknown, plates blur under headlights, and detection weakens. Flag night hours as lower-confidence automatically.
   - Speed: skip frames with no motion. For the semester demo, show a few hours and present 24h as the target use case.
2. **Checking suspects**: by appearance, not identity. Search by plate, vehicle type, colour and clothing colour. No face recognition, so the output is "a person matching this description appeared at 23:42", not "this is Ravi".
3. **"None of the suspects match"**: the system can't prove absence. It says "no confident match", plus the windows it couldn't check (too dark, view blocked, plate unreadable). The uncertainty flags prevent wrongly clearing a suspect.
4. **Abnormal activity**: ranked "unusual moments worth reviewing", not "crime detected". Signals: lingering, repeated passes, activity at unusual hours, sudden running, vehicles stopping in odd places, and the VLM's description of each candidate clip.
5. **Retrieving footage**: every answer comes with timestamps and clips.
6. **Humans decide**: the system narrows 24h down to about 10–20 minutes of clips plus a list of gaps. The investigator verifies and concludes.

**One-line summary:** It turns 24 hours of footage into a searchable record, answers questions with evidence clips, ranks unusual moments, and tells the investigator exactly which minutes it couldn't check.

**Demo note:** real theft footage is hard to get, so stage a mock scenario. Teammates act as suspects, plus one unusual event, so the ground truth is known end to end.
