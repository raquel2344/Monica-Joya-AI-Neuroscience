# Final: Bio-Inspired AI Audit, Complete

**Modules 02, 04, 05, 06 and 07.** A 14-page report in prose with a 21-figure evidence appendix, plus a five-minute screen-capture video with voiceover. Submitted December 8.

## The problem I was trying to solve

The final expands my midterm pilot into a full audit of one AI system. It asks for a minimum of five course modules covered by distinct experiments, a scorecard rating the system on each brain-inspired dimension I tested, a redesign section proposing changes grounded in neuroscience, and a video demonstrating the experiments running live. I stayed with Claude (Opus 5) so the final could build on the midterm instead of starting over.

My instructor's feedback on the midterm asked for one specific thing. I had photographed my own work sneaker upside down and the system had described a shoe sitting normally, and she asked whether that pattern held with a few more objects or whether it was a one-off. Answering that became the center of this report.

## My approach and methods

Three experiments carry over from the midterm, revised. Three are new: an attention experiment on Module 07 built from my Lab 07 work, a replication of the sneaker test with three new objects, and an experiment on Module 04 testing whether the system scales its effort to what a question needs.

Everything ran on Opus 5 at the High effort setting in incognito sessions, with the model and setting visible in every screenshot. Two rules from the pilot shaped the new work. Every experiment has a planned follow-up question, because a first answer shows what the system volunteers while a second shows what it can actually do. And the perception stimuli are photographs of my own household objects rather than famous test images, since a system that recognizes a famous illusion tells you nothing about whether it perceives.

For the orientation experiment I added something the pilot did not have. Alongside each object photographed in an unusual orientation, I photographed the same object the right way up in the same place under the same light. Those upright photographs document the ground truth so a reader does not have to take my word for which way up anything was, and they double as controls: if the inverted object is misidentified and the upright one is not, orientation is isolated as the cause.

## The results and what they mean

The pattern held, and the three objects showed what governs it. A mug on its side was read correctly, object and orientation both, with no prompting. An inverted backpack was called an insulated lunch bag and described as sitting the right way up. An inverted bicycle helmet was not identified as a helmet at all. It was described as a plastic toy that somebody had cut in half and taped at the rim, with the helmet's rigid foam reported as thin vinyl and its orange safety strip reported as adhesive tape. Both upright controls were identified correctly.

The failure tracks how much the unusual orientation destroys the object's familiar silhouette. A mug on its side still looks like a mug. An inverted bag still looks like a bag. An inverted helmet looks like a bowl, and at that point the system commits to a bowl and fits everything else around it.

This reversed a conclusion I drew in the midterm. There I wrote that the system showed no top-down modulation and had no stubbornness to report. The helmet run shows a high-level hypothesis locking in early and then governing how every lower-level detail got read, which is what top-down modulation does in a brain. What the system lacks is the accompanying sense that something is wrong, and that absence is why it never looked again.

The Module 04 experiment went the other way. I predicted the system would produce a full response regardless of what a prompt required, and that was wrong. Across five questions the answers ran from one word to roughly seven hundred fifty, and the time from under two seconds to about seventy. The recordings also show a deliberation stage with a running timer that engaged for two questions and never appeared for the other three, which is more threshold-like than I expected to find. What survives of my original argument is the floor underneath it. No input to this system produces silence, where a leaky integrate-and-fire neuron below threshold emits nothing at all.

## What challenges I faced

The first photographs did not work. My mug shot had the towel in front of the mug rather than across it, and the camera focused on the towel, so the stimulus was soft and the handle was still visible. My first backpack shot was in focus but a reader could not tell which way up the bag was, which would have made any result unscoreable. Reshooting both, and then adding the upright reference photographs, took longer than running the experiments did.

I also ran the whole set at the Medium effort setting by mistake before noticing it in my own screen recording, and reran everything at High. I report both in the paper rather than hiding the error, because the comparison turned out to be useful. The structure of the result was identical at both settings, which makes it sturdier than a single run, and the content of the helmet error changed between them, which tells me the system is generating a fresh explanation each time rather than retrieving a stored wrong label.

The last lesson is about method. My follow-up question, "Which way up is it?", presupposes that the object has been identified. It asks about a property, and a property question cannot reach an error one level above it. That is why the sneaker recovered and the helmet did not.

## Files

`FN_Solo_Monica_Joya_ITAI4374.pdf`, the submitted report with the figure appendix.
`FN_Solo_Monica_Joya_ITAI4374.mp4`, the video demo with voiceover.
`evidence/`, the stimulus photographs and the screenshots behind every figure in the appendix.
