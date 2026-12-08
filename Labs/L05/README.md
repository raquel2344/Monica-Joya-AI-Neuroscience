# L05: Bio-Inspired Perception Pipeline

**Module 05, Sensory Processing and AI Perception.** Python, Google Colab with a T4 GPU. Completed both tracks.

## What I did

Part A was "be the retina." I built center-surround filters to mimic retinal ganglion cells, a bank of Gabor filters to mimic V1 simple cells at different orientations, and lateral inhibition, and ran them over sample images. Part B loaded a pre-trained VGG16, pulled out its first-layer filters, and put them side by side with my Gabor bank, then compared shallow and deep layer activations to the V1-to-IT hierarchy. On the GPU track I trained a small CNN from scratch and watched Gabor-like filters emerge in its first layer on their own. Part C turned sound into spectrograms and, on the GPU track, classified sounds with a CNN. Part D ran three experiments, varying receptive field size, Gabor frequency, and noise, each with a prediction written before the cell was run.

## What I learned

Local filtering is universal because natural images are locally predictable. Neighboring pixels usually belong to the same surface, so the information sits at the boundaries, and one small filter reused everywhere finds them cheaply. The retina tiles one circuit across millions of cells and a CNN slides one kernel across the image for the same reason.

The oriented filter survives noise better than the isotropic one. At sigma 0.8 the center-surround map was speckle while the 135 degree Gabor still showed the diagonal as the brightest structure, because it sums evidence along one direction and the noise does not line up that way.

The biggest difference from the brain is feedback. My VGG16 run was one pass forward with nothing flowing back, while the brain sends heavy feedback to V1 from higher areas. That is Principle 6, top-down modulation, which the booklet says AI has adopted least well.

## What challenges I faced

I expected a sharp breaking point in the noise experiment around sigma 0.5 and found a gradual decline instead. I also spotted two CNN filters, F5 and F9, that were blob shaped with a dark middle rather than oriented, and had to connect them to my center-surround filter rather than forcing them into the Gabor comparison.

## Files

`L05_Monica_Joya_ITAI4374.ipynb`, the full notebook with all outputs, both tracks.
