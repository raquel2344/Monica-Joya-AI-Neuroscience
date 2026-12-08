# A04: Exploring Spiking Neurons with Wolfram

**Module 04, Spiking Neural Networks.** Wolfram Cloud notebook, exported to a 14-page PDF. Submitted October 7.

## The problem I was trying to solve

The assignment asked me to build a leaky integrate-and-fire neuron in the Wolfram Language, run it through six parts, and answer knowledge checks and reflections in plain language along the way. The model is one equation: the membrane voltage leaks back toward rest, input current pushes it up, and when it crosses threshold the neuron fires and resets. The course frames it as a leaky bucket, with a drain, a faucet, a tipping line, and a reset.

## My approach and methods

I built the neuron with NDSolve and used WhenEvent to catch each threshold crossing and record the spike time. Part B wrapped it in a Manipulate so I could drag the input current and watch the spike count change live. Part C swept the current from 0 to 40 nA and plotted the firing rate curve. Parts D through F ran experiments on threshold, time constant and input shape, including a sine wave input, and a reflection on what the model gets right and wrong about real neurons.

Two things I added beyond the guide. I printed the full firing-rate data table rather than reading counts off the plot, so every number in my write-up could be checked against actual output. And I added `SaveDefinitions -> True` to the Manipulate after discovering that Wolfram's PDF export re-renders the dashboard on a server that had never run my parameter cell, which was producing a broken plot in the exported file.

## The results and what they mean

The firing rate curve has a dead zone below the rheobase current, a sharp knee, and a rising slope. Printing the table showed that 27 nA and 28 nA both gave exactly 18 spikes, which a plot would have hidden, and let me explain why: small steps in current do not always produce small steps in spikes, because the spike count only changes when a whole extra cycle fits in the window.

The sine wave experiment showed the shortest spike intervals landing at the peaks of the input, and the first burst had only three spikes because the neuron started from rest rather than from a reset. For the reflection on why the model is simplified, I cited Golding and Oertel (2012) on auditory neurons that act as coincidence detectors, where a short time constant is the whole point.

## Files

`A04_Monica_Joya_ITAI4374.pdf`, the submitted 14-page export with all plots and answers.
`A04_Monica_Joya_ITAI4374.nb`, the Wolfram Cloud notebook, so the code is here as code.
