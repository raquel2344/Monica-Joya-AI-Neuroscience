# B01: Exploring Neural Information Processing (bonus lab)

**Modules 03 and 04, bonus points lab.** Python, Google Colab, plus a written analysis. Submitted November 8, 2026.

## What I did

I built a biological neuron and an artificial neuron side by side, then wired both into networks with the same weights to see where they agree and where they split. The biological neuron keeps the lab template's class and method names but runs the leaky integrate-and-fire model from Lab 04 inside, with a 2 ms refractory period. The artificial neuron is a weighted sum passed through sigmoid, ReLU, or tanh, switchable on one setting.

Part 1 tested the biological neuron under four input currents and traced its response curve. Part 2 ran the same three inputs through all three activation functions and plotted the sigmoid at four slopes next to a step function. Part 3 built a three-input, two-hidden, one-output network in both styles and ran three experiments: all eight input patterns through both networks, the same two inputs at three different timings, and recurrent inhibition from the output back into the network. The written analysis covers the comparison, what biological principles could give AI, and the limits of the artificial model, in under 1,000 words.

## What I learned

A threshold and an activation function are the same idea at different hardness settings. A sigmoid with slope 20 is already hard to tell from a step, and multiplying the artificial network's weights by five turned its smooth 0.49 to 0.72 ramp into a yes or no that matched the spiking network. The brain uses the hard version because a spike is a physical event. Networks use the soft version because gradient descent needs a slope.

Timing is information the artificial network cannot read. Inputs A and B switched on for the same total time, together, offset by 10 ms, or one after the other, made hidden unit h1 fire 31, 20, and 0 times. The artificial network saw the pattern (1, 1, 0) all three times and output 0.665 all three times.

Where a feedback connection lands matters more than how strong it is. Inhibiting one hidden unit left the output at 31 spikes because the other hidden unit carried the signal. Inhibiting input B, which feeds both hidden units, cut the whole chain to 16.

## What challenges I faced

The first version of the network reused Part 1's refractory handling, which pins the voltage at reset for 2 ms and ignores all input. Recurrent inhibition landed inside that window and was thrown away, so feedback had no effect at any strength. I changed the network so the voltage keeps integrating during the lockout while still blocking firing, and documented the side effect: a driven unit fires 31 times instead of 29.

That change exposed a second problem. With hidden weights of 0.8, spikes from a single input stacked up faster than they decayed and a hidden unit fired on its own after four spikes, which broke the coincidence detection. Dropping the weights to 0.7 gave a clean margin: one input tops out at 13.4 mV above rest, two together deliver 18.2, and the threshold is 15.

## Files

`B01_Implementation_Monica_Joya_ITAI4374.ipynb`, the full notebook with all outputs and 13 figures. Implementation and visualizations are combined in this one file, as the lab allows.

`B01_Analysis_Monica_Joya_ITAI4374.pdf`, the written analysis, 3 pages.
