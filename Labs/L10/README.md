# L10: Neural or Symbolic? Rebuild the Lab Loop

**Module 10, Neuro-Symbolic AI.** Written report with a diagram. Submitted October 26.

## What I did

The case study was Google Research's autonomous wet lab, where AI agents designed aptamers, ran them on a robot, and learned from the results across three rounds. Part 1 mapped the agent's predict, act, compare, update loop as a diagram, labeled each step with a concept from the Module 10 handout, and tagged each one Neural, Symbolic, or Both with a one-sentence reason. I ran one real episode around the loop, the alpha-thrombin rounds, which went from 0% binders to 42.1%.

Part 2 used a fictional robot called Gecko-Bot and its messy nine-round lab notebook to write three IF/THEN rules, one safety-check rule modeled on VERID's hardware checks, and a short explanation of what goes wrong when a rule is learned from too little data. Part 3 was a 227-word reflection on where a human has to stay in charge of a system that has memory and planning.

## What I learned

The thing that separates a pass from a fail in the Gecko-Bot table is not grip strength. Every extra-tacky design picked up the red block and every one of them failed, because it grabbed everything else too. Round 9 had the highest grip in the notebook and still failed. That is the same trap the wet-lab agents fell into when they chased raw binding strength and watched specificity collapse.

A rule can block an impossible move before the robot runs, like the 8-channel pipette that would not fit the trough. A rule cannot notice that the goal itself has drifted, because every individual action was legal. That is where a person belongs, and the more a system remembers and plans, the more a bad rule compounds across rounds.

## What challenges I faced

Deciding the tags. Act could reasonably be Both, since choosing what to run is neural, but I tagged it Symbolic because the rule-based gate is what defines that step. Either answer is defensible as long as the sentence explains it.

## Files

`L10_Monica_Joya_ITAI4374.pdf`, the submitted report.
`L10_Monica_Joya_ITAI4374.docx`, the Word version.
`L10_loop_diagram.png`, the Part 1 diagram on its own.
