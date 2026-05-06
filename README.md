Stroop + N-back: A Dual-Task Cognitive Experiment

This experiment is a combined paradigm designed to investigate the interaction between selective attention (Stroop Task) and working memory (N-back Task). This project was developed as part of the COGS 508 coursework.

The Experiment

In this integrated task, participants manage two cognitive processes simultaneously:

Stroop Component: Participants report the color of the text for various color names. Trials include congruent conditions (e.g., "RED" written in red) and incongruent conditions (e.g., "BLUE" written in green).

N-back Component: Participants must perform a memory task interleaved with the Stroop trials. This requires maintaining and updating a mental record of previous stimuli while resolving Stroop interference.

Stimuli and Logic
File: stroop_n-back.psyexp

Stimuli: Task conditions and word/color mappings are defined in trialTypes.xlsx.

Platform: Optimized for online data collection via Pavlovia using PsychoJS.

Analysing Your Data
After the experiment, data is saved in .csv format. Key analysis variables include:

Stroop Interference: Compare reaction times (rt) for incongruent vs. congruent trials.

Memory Accuracy: Track correct identifications within the N-back sequences.

Dual-Task Cost: Analyze the effect of N-back memory load on the magnitude of the Stroop effect.

Attribution

This experiment was adapted from the original Stroop demonstration project maintained by the Open Science Tools team.

Original Repository: https://gitlab.pavlovia.org/demos/stroop

Original Optimization: SLM (2022-01-20)

References

Stroop, J. R. (1935). Studies of interference in serial verbal reactions. Journal of Experimental Psychology, 18(6), 643-662.

Kirchner, W. K. (1958). Age differences in short-term retention of rapidly changing information. Journal of Experimental Psychology.