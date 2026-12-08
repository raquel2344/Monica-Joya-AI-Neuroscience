# L02: Cortical Column Voting Simulation

**Module 02, Foundations and the Model of the World.** Python, Google Colab.

## What I did

I built a simulation of Jeff Hawkins' Thousand Brains idea: a set of cortical columns that each get a noisy, partial view of an object, share their beliefs with their neighbors, and vote until they agree on what they are looking at. The five required functions create the sensory input, set up beliefs, run one voting round, loop until consensus, and plot the result. I then ran three experiments, raising the noise, adding more columns, and sweeping the vote weight from 0.1 to 0.9, and answered six analysis questions on what the results mean for the brain.

For the extension I took Challenge 3, a confidence threshold that lets the system say "I don't know." I added a wrapper around the existing voting function and tested it on 300 runs across five noise levels so I could measure what refusing to answer actually costs.

## What I learned

The vote weight has a sweet spot. At 0.1 the columns barely listen to each other and never converge. At 0.9 they copy the group and converge instantly but shallowly. 0.3 won, which is a real property of consensus systems and not something I built in.

Confidence is a report on the evidence, not on the answer. Across 300 runs the wrong answers averaged 0.35 confidence and the right ones 0.53, which is the whole reason a threshold can work. At the suggested 0.40 cutoff the system answers 87% of the time and accuracy rises from 94% to 98.5%.

## What challenges I faced

My baseline converged in one round, so the visualization had nothing to show. My first threshold test set used one seed and one target object and produced zero failures, which made the mechanism impossible to evaluate. And my first threshold sweep only reported accuracy of the answers given, which hid the correct answers being thrown away and made 0.60 look optimal when it refuses to answer nearly half the time.

## Files

`L02_Monica_Joya_ITAI4374.ipynb`, the full notebook with all outputs.
