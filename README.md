# Signal Sampling & Aliasing Demo

A Python script demonstrating **aliasing** — what happens when a continuous signal is sampled below the Nyquist rate — using NumPy and Matplotlib.

## Overview

A 0.2 Hz sine wave is generated and then sampled at three different intervals to show how sampling rate affects signal reconstruction:

- **Interval = 5 units** → severe undersampling, causing visible **aliasing** (the sampled points misrepresent the original signal's frequency)
- **Interval = 2.5 units** → improved sampling, closer to the original
- **Interval = 1 unit** → dense sampling, accurately captures the original signal shape

The script plots the original continuous signal alongside stem plots of the three sampled versions for visual comparison.

## Requirements

```bash
pip install numpy matplotlib
```

## Usage

```bash
python signal_aliasing_demo.py
```

Running the script displays a 4-panel figure (original signal + 3 sampling intervals) and prints a summary of where aliasing occurs.

## Concept

This demo illustrates the **Nyquist–Shannon sampling theorem**, which states that a signal must be sampled at more than twice its highest frequency to be accurately reconstructed. Sampling below this rate causes aliasing, where the sampled signal appears to have a different (lower) frequency than the original.

## Output
When the sampling interval is 5 units, the sampling frequency is below the Nyquist rate, so the sampled signal does not represent the original signal correctly and aliasing is observed.
When the sampling interval is reduced to 2.5 or 1 unit, the sampling frequency becomes sufficiently high, so the original signal can be represented correctly and aliasing is avoided.
Result: Aliasing occurs when the sampling frequency is less than twice the signal frequency.
- A matplotlib figure with 4 subplots comparing the original signal to three sampled versions
- Console output summarizing the signal frequency and which sampling intervals cause aliasing
