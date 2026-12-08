# L04: Simulating Spiking Neurons

**Module 04, Spiking Neural Networks.** Python, Google Colab.

## What I did

I built a leaky integrate-and-fire neuron from scratch, watched its voltage trace under a steady input, and then used it as the building block for the rest of the lab. Part B encoded the same five pixel values two ways, rate coding and latency coding, and compared what each one costs. Part C wired five neurons into a small network where neuron 3 only fires when two inputs arrive together, and neuron 4 sends inhibition back to neuron 1. Part D ran four experiments, changing the input current, the time constant and the threshold, and traced the full response curve. For the extension I added a 2 ms refractory period and compared the response curves with and without it.

## What I learned

Latency coding described five pixels with 5 spikes. Rate coding needed 203. On a chip that pays per spike, that is roughly 40 times the energy for the same information, and the latency version also delivers the brightest pixel at time zero instead of waiting out a 100 ms window.

A neuron can sit under input forever and never fire. With input 1.0 the leak and the push cancel at -60 mV, five millivolts short of threshold, and the voltage just stays there. The response curve has a dead zone, a knee, and a rising slope, and the cutoff at input 1.5 falls straight out of the settling level math.

The refractory period is what puts a ceiling on firing rate. Without it my response curve rose in a straight line to 475 spikes per second. With the 2 ms hold it bent over toward 500 and flattened, which is what a real neuron's curve looks like.

## What challenges I faced

The lab guide's plotting code used a box-drawing character, codepoint 9474, as the marker, and matplotlib rejected it. The keyboard pipe, codepoint 124, is a different character. Once I found that, three plots in the notebook needed the same fix.

In the network, neuron 4 fired 8 times but neuron 1 only lost 3 spikes to the inhibition. I had to print the timing to see why: every inhibitory hit landed about 0.2 ms after neuron 1 had just fired, so it deepened the reset rather than cancelling a spike.

## Files

`L04_Monica_Joya_ITAI4374.ipynb`, the full notebook with all outputs.
