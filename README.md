# Monica Joya — ITAI 4374: Neuroscience as a Model for AI

Houston City College, AI and Robotics program. Fall 2026. Instructor: Patricia McManus.

**Final project video demo:** https://youtu.be/ZLtbBoGREkY

## About me

I am working toward a Bachelor of Applied Technology in Artificial Intelligence and Robotics at Houston City College, with over 110 credit hours completed. I came to AI from oil and gas and from algorithmic trading, and I also run a pest control business with my father, which is where a lot of my examples in this course come from. What pulls me toward machine learning is the distance between what these systems do well and what they still cannot do, and this course is the first one I have taken that asks that question by comparing them directly to the brain.

## What this repository is

This is my portfolio for ITAI 4374. Every lab and assignment has its own folder with the submitted work and a README that explains what I did, what I learned, and what gave me trouble.

## Labs

| Folder | Lab | What it covers |
|---|---|---|
| `Labs/L02` | Cortical Column Voting Simulation | Built a simulation of cortical columns that each get noisy partial input, share beliefs with neighbors, and vote until they agree on what they are seeing. Ran experiments on noise level, column count and vote weight, plus an extension that lets the columns answer "I don't know" (Module 02, Thousand Brains Theory) |
| `Labs/L04` | Simulating Spiking Neurons | One leaky integrate-and-fire neuron, then spike encoding, then a five-neuron spiking network with inhibition. Measured the response curve and added a 2 ms refractory period as the extension challenge (Module 04) |
| `Labs/L05` | Bio-Inspired Perception Pipeline | Center-surround and Gabor filters that mimic the retina and V1, compared against the first-layer filters of a pre-trained CNN, then spectrograms for hearing. Completed the GPU track, training a small CNN and watching Gabor-like filters emerge (Module 05) |
| `Labs/L07` | A Practice Audit for Your Midterm Project | Seven hands-on experiments testing an AI system's memory and attention (Modules 06 and 07), plus a BERT attention visualization |
| `Labs/L10` | Neural or Symbolic? Rebuild the Lab Loop | Mapping an autonomous wet-lab agent's predict, act, compare, update loop and tagging each step neural or symbolic (Module 10) |
| `Labs/B01` | Exploring Neural Information Processing (bonus) | A biological neuron and an artificial neuron built side by side, then wired into networks with identical weights. Three experiments on input patterns, spike timing and recurrent inhibition, plus a 3-page written analysis (Modules 03 and 04) |

## Assignments

| Folder | Assignment | What it covers |
|---|---|---|
| `Assignments/A01` | A Conversation Between Brain and AI | A written dialogue between my own brain and Claude about energy efficiency: a brain runs on about 20 watts while AI training and inference pull megawatts, and the way forward is selective processing (Module 01) |
| `Assignments/A03` | Bridging Neuroscience and Artificial Intelligence | A 21-page report mapping biological neuron components onto artificial ones, comparing brain regions to modern AI architectures, and looking at which learning rules AI has borrowed from biology (Modules 02 and 03) |
| `Assignments/A04` | Exploring Spiking Neurons with Wolfram | A leaky integrate-and-fire neuron built and tested in Wolfram Cloud |
| `Assignments/Midterm` | Bio-Inspired AI Audit, Pilot | Auditing Claude (Opus 5) through three experiments on Modules 02, 05 and 06, with a 20-figure evidence appendix |
| `Assignments/Final` | Bio-Inspired AI Audit, Complete | Expands the midterm to five modules (02, 04, 05, 06, 07). A 14-page report with a 21-figure appendix, a Brain vs. AI scorecard, five redesign recommendations, and a five-minute video demo. Includes a replication my instructor asked for, which reversed one of my midterm conclusions |

## How the folders are organized

```
Monica-Joya-AI-Neuroscience/
├── README.md
├── Labs/
│   ├── L02/   README.md + notebook
│   ├── L04/   README.md + notebook
│   ├── L05/   README.md + notebook
│   ├── L07/   README.md + notebook + evidence/ screenshots
│   ├── L10/   README.md + report + loop diagram
│   └── B01/   README.md + notebook + written analysis (bonus)
└── Assignments/
    ├── A01/   README.md + report
    ├── A03/   README.md + report
    ├── A04/   README.md + Wolfram notebook + PDF export
    ├── Midterm/   README.md + report + evidence/ screenshots
    └── Final/   README.md + report + video + evidence/ screenshots
```
