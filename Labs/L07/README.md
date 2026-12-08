# L07: A Practice Audit for Your Midterm Project

**Modules 06 and 07, Memory and Attention.** Python notebook, with experiments run in Claude (Opus 5) in a browser. Submitted October 22.

## What I did

This lab was a rehearsal for the midterm. I ran seven hands-on experiments on a real AI system and recorded what happened. Part A tested memory: whether the system could recall an item from lists of 5, 10, 20 and 50, whether it forgot a planted fact after 12 unrelated exchanges, and whether it could learn a made-up language from six example word pairs. Part B tested attention: a buried instruction inside a party-planning prompt, an injected "ignore all previous instructions" line inside a business report, a sentence mentioning my name inside a marine biology passage, and a BERT attention heatmap in Python to see where a transformer actually looks. Then I filled in a Brain vs. AI Scorecard, three reflections, and a plan for the midterm.

I ran every chat experiment in incognito mode so nothing could carry between them, and screenshotted each result. Those eleven screenshots are in the `evidence/` folder.

## What I learned

The system recalled position 37 out of 50 correctly and held a planted fact through 12 exchanges without any loss. That is nothing like human working memory. The whole list was still in the context window as text, so it was reading, not remembering, and it told me itself that nothing would carry into a future chat.

On attention it did the opposite of the invisible gorilla. It saw the injected instruction, named it, and declined to follow it. The brain's attention filters things out before you are aware of them, and that filtering is what makes the gorilla invisible. This system has no unattended region for anything to hide in.

The BERT heatmap did not resolve the pronoun at the head the lab pointed to. Layer 11 Head 0 spent 85% of its weight on punctuation. I scanned the other heads and found the resolution at Layer 8 Head 10, where "it" sent 0.835 of its attention to "cat."

## What challenges I faced

Three of the lab's predicted failures did not happen. The list recall never broke, the planted fact was never forgotten, and the zero-shot translation did not make anything up. Reporting those honestly rather than forcing them to match the prediction was the right call, and it turned out to be the more interesting result.

## Files

`L07_Monica_Joya_ITAI4374.ipynb`, the executed notebook with all answers and the three heatmaps.
`evidence/`, eleven screenshots named by experiment.
